# 0004. Enforce ticket visibility in `get_queryset` (404 instead of 403)

- Status: accepted
- Date: 2026-11-30

## Context

Customers may only see their own tickets; support staff (agents and admins) see all
of them. This rule has to hold for every endpoint that touches a ticket: list,
retrieve, update, delete, and nested actions such as `/tickets/{id}/comments/`.

A per-action check is easy to forget when a new action is added, and a single
missed check is a data leak.

## Decision

We will scope tickets in `TicketViewSet.get_queryset()`:

```python
if self.current_user.is_support_staff:
    return tickets
return tickets.filter(created_by=self.current_user)
```

Every DRF code path that loads tickets goes through this method: `list` filters it,
and `retrieve`, `update`, `destroy` and custom actions call `get_object()`, which looks
the object up within this queryset. A ticket outside the user's scope is therefore
reported as **404 Not Found**, not 403 Forbidden.

Rails equivalent: `current_user.tickets.find(params[:id])` rather than
`Ticket.find(params[:id])` followed by an authorization check.

## Alternatives considered

- **Object-level permission class returning 403**: explicit, but needs to be attached
  to every view, and 403 confirms that a ticket with that id exists, which allows
  enumerating ids.
- **Checks inside each action**: the most visible, and the easiest to forget.

## Consequences

- One place defines visibility; new actions that use `get_object()` are protected
  automatically (the comments action got it with no extra code).
- Ticket ids of other users are not revealed.
- 404 is less helpful when debugging: "doesn't exist" and "not yours" look the same.
- Rules of the form "can see but cannot edit" don't fit a queryset filter; they will
  need a permission class on top of this.
- Code that bypasses the viewset (admin, shell, Celery tasks) is not covered and must
  apply its own rules.
