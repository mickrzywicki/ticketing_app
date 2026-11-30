---
name: quality-checks
description: Run formatting, linting, type checks and tests for the core and/or notifier services, the same checks CI runs. Use before declaring a change done or when asked to "check" or "run CI locally".
---

# Quality checks

Run the checks for every service the change touches (`services/core`, `services/notifier`).
In each service directory, in this order (format first, so lint doesn't fail on
issues the formatter would fix):

```bash
uv run ruff format .
uv run ruff check --fix .
uv run mypy .
uv run pytest
```

For core, also:

```bash
uv run python manage.py makemigrations --check --dry-run
```

Core tests need Postgres: if they fail to connect, run `docker compose up -d db`
from the repository root.

Report results per service: what passed, and for failures the exact error lines.
Do not silence a lint warning (e.g. by deleting an "unused" variable) without
checking whether it points to a real bug, such as a value that should have been used.
