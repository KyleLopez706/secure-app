# =============================================================
#  Multi-stage build — minimal, non-root, reproducible image
# =============================================================

# ── Stage 1: isolated dependency compilation ─────────────────
FROM python:3.13-slim AS builder

WORKDIR /build

COPY requirements.txt .

# Install ONLY runtime deps into a relocatable prefix.
# --no-cache-dir keeps the layer lean.
# Version pins are already enforced in requirements.txt.
RUN pip install --no-cache-dir --prefix=/install \
        flask==3.1.1 \
        gunicorn==23.0.0

# ── Stage 2: hardened runtime image ──────────────────────────
FROM python:3.13-slim AS runtime

# Metadata — consumed by Syft when generating the SBOM
LABEL org.opencontainers.image.title="secure-app" \
      org.opencontainers.image.description="DevSecOps demo microservice" \
      org.opencontainers.image.source="https://github.com/acme/secure-app" \
      org.opencontainers.image.licenses="MIT"

# Drop root — least-privilege execution
RUN addgroup --system appgroup \
 && adduser  --system --ingroup appgroup --no-create-home appuser

WORKDIR /app

# Pull pre-built packages from builder; no compiler toolchain in runtime layer
COPY --from=builder /install /usr/local

# Application source only — tests and dev tooling are excluded
COPY app/ ./app/

USER appuser

EXPOSE 8080

HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8080/health')"

CMD ["gunicorn", "--workers", "2", "--bind", "0.0.0.0:8080", \
     "--access-logfile", "-", "--error-logfile", "-", \
     "app.main:create_app()"]