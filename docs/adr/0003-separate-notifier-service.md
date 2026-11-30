# 0003. Extract notifications into a separate Flask service

- Status: accepted
- Date: 2026-11-30

## Context

Notifications will eventually go out through several channels (e-mail, Slack, SMS),
each with its own provider SDK, credentials, rate limits and failure modes. None of
that is ticketing logic. The core API should decide *that* someone needs to be told
something, not *how* it is delivered.

At the current size a single Django application could do all of this. A second
goal of the project is to practise service-to-service communication: an HTTP
contract between services, separate deployment and independent failure.

## Decision

We will run notification delivery as a separate service, `notifier`, built with
Flask and served by Gunicorn. Core talks to it through one endpoint:

```
POST /events
{"type": "comment.created", "ticket_id": 42,
 "recipient": "alice@example.com", "message": "..."}
```

The notifier validates required fields (400 on bad input) and responds
`202 Accepted`: it has taken responsibility for the event, delivery happens on its side.

Flask was chosen over a second Django project because the service needs no ORM,
admin or auth: a small app with one blueprint is enough.

## Alternatives considered

- **Keep notifications inside core** (a Django app plus the Celery task): fewer moving
  parts, and the right choice for a small team. Rejected mainly for the reasons in
  the context above.
- **FastAPI**: a good fit for a small JSON service with typed models; Flask was
  chosen to keep the dependency footprint minimal and the code familiar.
- **Core publishing to a message broker, notifier consuming**: looser coupling, but
  needs a broker topology and consumer logic; HTTP is simpler while there is one
  consumer.

## Consequences

- Provider integrations, secrets and dependencies stay out of core.
- The notifier can be deployed, scaled and restarted independently; when it is down,
  the Celery task retries (see [0002](0002-send-notifications-asynchronously-after-commit.md)).
- An extra network hop, a second deployment, and a second CI job to maintain.
- The `/events` payload is a contract with no shared schema: renaming a field in core
  can break the notifier and only tests on both sides catch it. A shared schema
  (e.g. Pydantic models or OpenAPI) is a candidate follow-up.
