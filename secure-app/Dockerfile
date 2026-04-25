# ── Stage 1: dependency installation ────────────────────────────────────────
FROM python:3.13-slim AS builder

WORKDIR /build

# Install only runtime dependencies into an isolated prefix
COPY requirements.txt .
RUN pip install --no-cache-dir --prefix=/install \
        flask==3.1.1 \
        gunicorn==23.0.0


# ── Stage 2: minimal production image ───────────────────────────────────────
FROM python:3.13-slim AS runtime

# Security: run as non-root
RUN addgroup --system appgroup && adduser --system --ingroup appgroup appuser

WORKDIR /app

# Bring in pre-built dependencies from builder
COPY --from=builder /install /usr/local

# Copy application source only (no tests, no dev tooling)
COPY app/ ./app/

USER appuser

EXPOSE 8080

# Gunicorn: 2 workers, bind to all interfaces on port 8080
CMD ["gunicorn", "--workers", "2", "--bind", "0.0.0.0:8080", "app.main:create_app()"]