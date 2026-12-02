FROM python:3.13-slim

COPY --from=ghcr.io/astral-sh/uv:latest /uv /usr/local/bin/uv

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    UV_PROJECT_ENVIRONMENT=/opt/venv \
    PATH="/opt/venv/bin:$PATH"

WORKDIR /app

COPY pyproject.toml uv.lock ./
RUN uv sync --frozen --no-dev

COPY . .

# Like `rails assets:precompile`: bake static files into the image. Settings require
# these variables, but collectstatic never touches the database or signs anything.
RUN SECRET_KEY=collectstatic-only DATABASE_URL=sqlite:// \
    python manage.py collectstatic --noinput

# Don't run as root in the container (Kubernetes can enforce this with runAsNonRoot).
# With a home directory: Gunicorn's control server keeps its socket there.
RUN useradd --uid 1000 --create-home app
USER 1000

EXPOSE 8000
# Production server. docker-compose overrides this with runserver for local development.
CMD ["gunicorn", "config.wsgi", "--bind", "0.0.0.0:8000", "--workers", "2", "--access-logfile", "-"]
