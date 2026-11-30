# AGENTS.md

Instructions for AI coding agents (Codex, Claude Code, ...) working in this repository.
Human-facing docs are in [README.md](README.md); design decisions in [docs/adr/](docs/adr/).

If `AGENTS.local.md` exists in the repository root, read it and follow it as well
(personal, git-ignored preferences of the current developer).

## Project

Helpdesk: a ticketing system split into services.

```
core (Django API) ──► Redis ──► worker (Celery) ──HTTP──► notifier (Flask)
        │
        └── PostgreSQL
```

| Path | What it is |
|---|---|
| `services/core` | Django 6 + DRF API: `apps/accounts` (custom `User` with `role`), `apps/tickets` (`Ticket`, `Comment`, `TicketViewSet`, Celery tasks). Settings in `config/`. |
| `services/notifier` | Flask app (application factory + blueprint): `POST /events`, `GET /health`. |
| `docs/adr/` | Architecture Decision Records. |
| `docker-compose.yml` | db (Postgres, host port 5433), redis, core, worker, notifier (host port 5001). |
| `.github/workflows/ci.yml` | CI: lint, types, tests for both services. |

Each service is a separate uv project with its own `pyproject.toml`, `uv.lock` and `.venv`.
**Run commands from the service directory**, not the repo root.

## Commands

```bash
# in services/core or services/notifier
uv sync                                   # install deps
uv run ruff format . && uv run ruff check --fix .
uv run mypy .
uv run pytest                             # core needs Postgres: docker compose up -d db

# core only
uv run python manage.py makemigrations    # after model changes; CI runs makemigrations --check
uv run python manage.py migrate

# whole stack
docker compose up --build
docker compose restart worker             # after changing Celery tasks
```

A change is done when ruff (format + check), mypy and pytest all pass in every
service it touches.

## Conventions

- Python 3.13, type hints on new code; mypy runs with django-stubs and drf-stubs.
- Code, comments, docstrings and commit messages in English.
- Configuration comes from environment variables (django-environ, `.env` is git-ignored;
  keep `.env.example` in sync when adding a variable).
- Authorization for tickets lives in `TicketViewSet.get_queryset()`: out-of-scope objects
  return 404. New ticket actions must load objects with `get_object()`
  ([ADR 0004](docs/adr/0004-scope-ticket-visibility-in-get-queryset.md)).
- Side effects after a write (Celery tasks) are scheduled with
  `transaction.on_commit(...)` and receive ids, not model instances
  ([ADR 0002](docs/adr/0002-send-notifications-asynchronously-after-commit.md)).
- Core ↔ notifier contract is `POST /events` with `type`, `ticket_id`, `recipient`,
  `message`. Changing it means updating both services and their tests.
- Never edit applied migrations; create a new one.

## Tests

- pytest + pytest-django; test data via factory_boy factories in each app's
  `factories.py` (`UserFactory`, `AgentFactory`, `TicketFactory`, `CommentFactory`).
- Set explicitly any value a test asserts on (e.g. `username="alice"`); factory
  sequences are not reset between tests.
- API tests use the `api_client` fixture (`conftest.py`) with `force_authenticate`.
- Mock where a name is used, not where it is defined
  (`patch("apps.tickets.tasks.httpx.post")`).
- `on_commit` callbacks don't run in tests; wrap the request in
  `django_capture_on_commit_callbacks(execute=True)`.
- Every bug fix or new branch of logic gets a test.

## Architecture decisions

A decision that is hard to reverse, spans services, or would make a newcomer ask
"why?" gets an ADR: copy `docs/adr/template.md`, number it, add it to `docs/adr/README.md`.
