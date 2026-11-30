# 0002. Send notifications asynchronously via Celery after commit

- Status: accepted
- Date: 2026-11-30

## Context

When someone comments on a ticket, the other side (the ticket author, or the
assigned agent) should be notified. Delivering a notification means an HTTP call to
the notifier service, which will in turn talk to external providers (e-mail, chat).

If the API request did that work itself, a slow or unavailable notifier would make
adding a comment slow or fail it, even though the comment was saved correctly.
Notification delivery should not affect the result of the user's action.

## Decision

We will deliver notifications from a Celery task (`notify_comment_created`), with
Redis as the broker. The view schedules the task with
`transaction.on_commit(lambda: notify_comment_created.delay(comment.id))`.

- **After commit**: the worker runs in a separate process and only sees committed
  data. Enqueuing before the transaction commits could let the worker look up a
  comment that doesn't exist yet (or never will, if the transaction rolls back).
- **Only the id is passed**: the task loads a fresh copy from the database, so the
  message stays small and serialisable, and the task works on current data. A
  comment deleted in the meantime is skipped.
- **Retries**: the task retries on `httpx.HTTPError` (network errors and 4xx/5xx via
  `raise_for_status`) with exponential backoff, up to 5 times.

## Alternatives considered

- **Synchronous HTTP call in the view**: simplest, but couples API latency and
  availability to the notifier.
- **Background thread in the web process**: no extra infrastructure, but work is lost
  on restart and there are no retries or visibility.
- **Django signals**: run synchronously in the same request, so they only move the
  problem, not solve it.
- **Transactional outbox** (write the event to a table in the same transaction, relay
  it separately): guarantees no event is lost, at the cost of an extra table and a
  relay process. Not justified at this size; the natural next step if lost
  notifications become a problem.

## Consequences

- Adding a comment stays fast and succeeds regardless of the notifier's state.
- Redis and a worker process are now required to run the system (in Docker Compose
  and in production).
- Notifications arrive with a small delay.
- Delivery is at-least-once: with retries and `CELERY_TASK_ACKS_LATE`, a notification
  can be sent twice. Consumers must tolerate duplicates.
- If Redis is unavailable between the commit and `.delay()`, the notification is lost
  (see the outbox alternative above).
- Tests must account for `on_commit`: callbacks never run inside a test transaction
  unless captured with `django_capture_on_commit_callbacks(execute=True)`.
