# 0001. Record architecture decisions

- Status: accepted
- Date: 2026-11-30

## Context

The project is split into services (Django API, Celery worker, Flask notifier) and
several choices were made along the way that are not obvious from the code alone:
why a background queue, why a second service, why some endpoints return 404 instead
of 403. Code shows *what* was built; it doesn't show *why*, or what else was considered.

## Decision

We will record significant architecture decisions as short Markdown files in
`docs/adr/`, numbered sequentially, using the format in [template.md](template.md)
(based on Michael Nygard's ADR format).

An ADR is written when a decision is hard to reverse, affects more than one
component, or would make a new team member ask "why is it like this?".

## Alternatives considered

- **Wiki or external docs**: drift away from the code and aren't reviewed in pull requests.
- **Code comments only**: good for local details, but cross-cutting decisions have no
  single place to live.

## Consequences

- Decisions are versioned and reviewed together with the code that implements them.
- ADRs are immutable once accepted: changing a decision means a new ADR that
  supersedes the old one, so the history of reasoning is kept.
- Writing them takes a little time for every significant change.
