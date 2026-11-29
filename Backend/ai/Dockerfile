# syntax=docker/dockerfile:1

# Python 3.12 matches the existing development environment and remains in
# security support. The explicit Debian slim tag keeps the base predictable
# without changing the application's dependency versions.
FROM python:3.12-slim-bookworm

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    VIRTUAL_ENV=/opt/venv \
    PATH="/opt/venv/bin:$PATH" \
    PORT=8000

WORKDIR /app

# Run the service as a dedicated non-root user. Package installation happens
# before USER because it requires write access to the virtual environment.
RUN python -m venv "$VIRTUAL_ENV" \
    && addgroup --system smartflood \
    && adduser --system --ingroup smartflood --no-create-home smartflood

# Copy only the dependency manifest first so application edits do not force a
# reinstall of the Python dependency layer. The existing requirements ranges
# are intentionally preserved; a fully hashed lockfile is a future task.
COPY requirements.txt ./
RUN pip install --no-cache-dir --disable-pip-version-check -r requirements.txt

COPY --chown=smartflood:smartflood app ./app

USER smartflood
EXPOSE 8000

# FastAPI already exposes /health. This verifies process liveness only and
# deliberately does not turn external database availability into a flapping
# container health state.
HEALTHCHECK --interval=30s --timeout=5s --start-period=20s --retries=3 \
  CMD-SHELL python -c "import os, urllib.request; urllib.request.urlopen('http://127.0.0.1:' + os.getenv('PORT', '8000') + '/health', timeout=3)"

# The shell is intentional: it expands the runtime PORT variable while
# preserving the existing Gunicorn/Uvicorn production startup architecture.
CMD ["sh", "-c", "exec gunicorn app.main:app -k uvicorn.workers.UvicornWorker --bind 0.0.0.0:${PORT}"]
