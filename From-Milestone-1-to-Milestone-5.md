## Table of Contents

1. [Initial Codebase (What You Start With)](#1-initial-codebase-what-you-start-with)
2. [Milestone 1 – Admin API (schemas + endpoints + tests)](#2-milestone-1--admin-api-schemas--endpoints--tests)
3. [Milestone 2 – Prediction Cache (Redis‑backed)](#3-milestone-2--prediction-cache-redisbacked)
4. [Milestone 3 – API Key Authentication](#4-milestone-3--api-key-authentication)
5. [Milestone 4 – Rate Limiting (Redis‑backed)](#5-milestone-4--rate-limiting-redisbacked)
6. [Milestone 5 – Observability (Prometheus Metrics + Structured Logging)](#6-milestone-5--observability-prometheus-metrics--structured-logging)
7. [Final Project Structure](#7-final-project-structure)
8. [Running and Testing the Application](#8-running-and-testing-the-application)
9. [Conclusion and Next Steps](#9-conclusion-and-next-steps)

---

## 1. Initial Codebase (What You Start With)

The key facts:

- **Project Name**: ModelForge – a production‑style ML serving gateway.
- **Language**: Python 3.11 with FastAPI.
- **Database**: PostgreSQL (via psycopg2).
- **Current Phase**: MVP Phase 1 is ~85‑90% complete.
- **Already Implemented**:
  - `repositories/model_repository.py` – CRUD for model metadata, traffic weights, rollback.
  - `services/traffic_router.py` – weighted random router.
  - `services/model_service.py` – loads models from disk and runs predictions.
  - `services/inference_service.py` – orchestrates selection and prediction.
  - `api/prediction.py` – `/predict` endpoint (without auth).
  - `schemas/prediction.py` – request/response schemas.
  - Basic tests for router and some services.
- **Known Issues** (from the handoff):
  - Indexing mismatches in `model_service` and `inference_service` (already fixed in the current codebase, but you’ll adopt the fixed versions).
  - `repositories/model_repository.py` uses `RETURNING *` – that’s correct.
  - `db/models.py` was mostly comments – we improved it.
- **Environment**: You need a `.env` file with `POSTGRES_*` variables and later `REDIS_*` and `MODELFORGE_API_KEY`.

---

## 2. Milestone 1 – Admin API (schemas + endpoints + tests)

**Goal**: Expose HTTP endpoints to manage models (register, list, update weight/status, rollback).

**Files to create/modify**:

- `schemas/model.py` – add response schemas.
- `api/admin.py` – implement all endpoints.
- `tests/test_admin_api.py` – already existed, but we updated to match new response models.

### Step 2.1 – Extend Schemas

**File**: `schemas/model.py`

Add `ModelResponse` and `StatusUpdateResponse` for structured API responses.

```python
# schemas/model.py (add these classes)

class ModelResponse(BaseModel):
    id: int
    name: str
    version: str
    artifact_path: str
    status: str
    traffic_weight: int

class StatusUpdateResponse(BaseModel):
    status: str  # e.g., "success"
```

### Step 2.2 – Implement Admin Endpoints

**File**: `api/admin.py`

Create all required routes (`POST /admin/models`, `GET /admin/models`, `PUT /admin/models/{version}/weight`, etc.) using the repository methods. Use the new response models. Include validation for status values.

**Key snippets**:

```python
from fastapi import APIRouter, HTTPException, status, Depends
from app.repositories.model_repository import ModelRepository
from app.schemas.model import ModelCreate, UpdateWeightRequest, ModelResponse, StatusUpdateResponse

router = APIRouter()
model_repository = ModelRepository()

@router.post("/admin/models", status_code=status.HTTP_201_CREATED)
def register_model(model: ModelCreate):
    created = model_repository.create_model(**model.model_dump())
    if not created: raise HTTPException(400, "Failed")
    return {"status": "success", "model": created}

@router.get("/admin/models", response_model=list[ModelResponse])
def get_models():
    models = model_repository.list_models()
    return [ModelResponse(id=m[0], name=m[1], version=m[2],
                          artifact_path=m[3], status=m[4], traffic_weight=m[5])
            for m in models]

# ... similarly for weight, status, rollback, get by id/version, delete
```

### Step 2.3 – Update Tests

**File**: `tests/test_admin_api.py` – Already existed; we only adjusted assertions to match `ModelResponse` fields (e.g., check `retrieved["id"]` instead of `retrieved[0]`).

**Run the tests**:
```bash
pytest tests/test_admin_api.py -v
```

---

## 3. Milestone 2 – Prediction Cache (Redis‑backed)

**Goal**: Reduce latency by caching predictions in Redis. Key format: `version:sha256(features)`. TTL = 1 hour.

**Files to create/modify**:

- `services/cache_service.py` – new.
- `services/inference_service.py` – integrate cache.
- `tests/test_cache_service.py` – new tests.
- `docker-compose.yml` – add Redis service.
- `requirements.txt` – add `redis`.

### Step 3.1 – Create Cache Service

**File**: `services/cache_service.py`

```python
import hashlib, json, redis, os

class CacheService:
    def __init__(self, redis_client=None):
        if not redis_client:
            self.redis_client = redis.Redis(
                host=os.getenv("REDIS_HOST", "localhost"),
                port=int(os.getenv("REDIS_PORT", 6379)),
                db=int(os.getenv("REDIS_DB", 0)),
                decode_responses=True
            )
        else: self.redis_client = redis_client

    def generate_cache_key(self, version: str, features: list[float]) -> str:
        feature_str = json.dumps(sorted(features))
        hash_obj = hashlib.sha256(feature_str.encode())
        return f"{version}:{hash_obj.hexdigest()}"

    def get(self, key: str): return self.redis_client.get(key)
    def set(self, key: str, prediction: str, ttl_seconds=3600):
        self.redis_client.set(key, prediction, ex=ttl_seconds)
```

### Step 3.2 – Integrate into Inference Service

**File**: `services/inference_service.py`

Add cache check before calling `model_service.predict`:

```python
from app.services.cache_service import CacheService

class InferenceService:
    def __init__(self, ..., cache_service: CacheService = None):
        # ... other inits ...
        self.cache_service = cache_service or CacheService()

    def predict(self, features: list[float]) -> dict:
        # ... get active models, select version ...
        cache_key = self.cache_service.generate_cache_key(selected_version, features)
        cached = self.cache_service.get(cache_key)
        if cached:
            return {"prediction": cached, "model_version": selected_version}
        prediction = self.model_service.predict(selected_version, features)
        self.cache_service.set(cache_key, prediction)
        return {"prediction": prediction, "model_version": selected_version}
```

### Step 3.3 – Write Cache Tests

**File**: `tests/test_cache_service.py`

Test key generation, cache hit, miss, store, version isolation (all provided in previous messages). Use `unittest.mock` to mock Redis.

### Step 3.4 – Add Redis to Docker Compose

**File**: `docker-compose.yml`

```yaml
services:
  redis:
    image: redis:7-alpine
    container_name: modelforge-redis
    ports:
      - "6379:6379"
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 5s
      retries: 5
  api:
    environment:
      REDIS_HOST: redis
      REDIS_PORT: 6379
    depends_on:
      redis:
        condition: service_healthy
```

**Add `redis` to `requirements.txt`**.

---

## 4. Milestone 3 – API Key Authentication

**Goal**: Protect `/predict` and all `/admin/*` endpoints with a static API key sent in `X-API-Key` header.

**Files**:

- `middleware/api_key_auth.py` – new dependency.
- `api/prediction.py` – add `Depends`.
- `api/admin.py` – add global router dependency.
- `tests/test_api_key_auth.py` – new tests.

### Step 4.1 – Create Authentication Dependency

**File**: `middleware/api_key_auth.py`

```python
import os
from fastapi import HTTPException, Security, status
from fastapi.security import APIKeyHeader

api_key_header = APIKeyHeader(name="X-API-Key", auto_error=False)
VALID_API_KEY = os.getenv("MODELFORGE_API_KEY", "dev-api-key-123")

def validate_api_key(api_key: str = Security(api_key_header)):
    if not api_key: raise HTTPException(401, "Missing API Key")
    if api_key != VALID_API_KEY: raise HTTPException(401, "Invalid API Key")
    return api_key
```

### Step 4.2 – Protect Endpoints

**Prediction endpoint** – add `Depends`:

```python
# api/prediction.py
@router.post("/predict")
def predict(request: PredictionRequest, _: str = Depends(validate_api_key)):
    # ...
```

**Admin router** – apply globally:

```python
# api/admin.py
router = APIRouter(dependencies=[Depends(validate_api_key)])
```

### Step 4.3 – Update Tests

We created `tests/conftest.py` to override both the auth and rate limit dependencies for tests, so that all existing tests pass without sending headers. Then we wrote `tests/test_api_key_auth.py` that uses `app.dependency_overrides` to clear overrides and test real validation.

**Key fixture in `conftest.py`**:
```python
@pytest.fixture(autouse=True)
def override_api_key():
    app.dependency_overrides[validate_api_key] = lambda: "test-api-key"
    yield
    app.dependency_overrides.clear()
```

---

## 5. Milestone 4 – Rate Limiting (Redis‑backed)

**Goal**: Limit requests per API key per minute (fixed window). Return `429` when exceeded.

**Files**:

- `middleware/rate_limit.py` – new class and dependency.
- `api/prediction.py` – replace auth dep with rate limit dep.
- `api/admin.py` – replace router dep.
- `tests/test_rate_limit.py` – new tests.
- `docker-compose.yml` – add `RATE_LIMIT_PER_MINUTE` env var.

### Step 5.1 – Create Rate Limiter

**File**: `middleware/rate_limit.py`

```python
import os, redis
from fastapi import Request, Depends, HTTPException, status
from app.middleware.api_key_auth import validate_api_key

class RateLimiter:
    def __init__(self, redis_client=None):
        if not redis_client:
            self.redis_client = redis.Redis(
                host=os.getenv("REDIS_HOST", "localhost"),
                port=int(os.getenv("REDIS_PORT", 6379)),
                db=int(os.getenv("REDIS_DB", 0)),
                decode_responses=True
            )
        else: self.redis_client = redis_client
        self.limit = int(os.getenv("RATE_LIMIT_PER_MINUTE", 5))
        self.window = 60

    def check_rate_limit(self, api_key: str, endpoint: str) -> bool:
        key = f"rate_limit:{api_key}:{endpoint}"
        current = self.redis_client.incr(key)
        if current == 1:
            self.redis_client.expire(key, self.window)
        return current <= self.limit

_rate_limiter = None
def get_rate_limiter():
    global _rate_limiter
    if not _rate_limiter: _rate_limiter = RateLimiter()
    return _rate_limiter

async def check_rate_limit(request: Request,
                           api_key: str = Depends(validate_api_key),
                           limiter: RateLimiter = Depends(get_rate_limiter)):
    if not limiter.check_rate_limit(api_key, request.url.path):
        raise HTTPException(status.HTTP_429_TOO_MANY_REQUESTS, "Rate limit exceeded")
    return api_key
```

### Step 5.2 – Apply to Endpoints

- `api/prediction.py`: change dependency to `check_rate_limit`.
- `api/admin.py`: router dependencies = `[Depends(check_rate_limit)]`.

### Step 5.3 – Update Tests

In `conftest.py`, add an override for `check_rate_limit` to always pass. Write `tests/test_rate_limit.py` with unit tests (mocking Redis) and integration tests (overriding the dependency to raise 429).

**Environment**: Add `RATE_LIMIT_PER_MINUTE=5` to `.env` and `docker-compose.yml`.

---

## 6. Milestone 5 – Observability (Prometheus Metrics + Structured Logging)

**Goal**: Expose `/metrics` with Prometheus data; track request count, latency, errors, cache hits/misses, active models. Also add correlation IDs and JSON logging.

**Files**:

- `services/metrics_service.py` – Prometheus definitions.
- `middleware/metrics_middleware.py` – middleware to collect HTTP metrics.
- `middleware/correlation_id.py` – middleware for correlation ID.
- `services/logging_service.py` – JSON logger with correlation ID.
- `main.py` – add middleware and `/metrics` endpoint.
- `services/inference_service.py` – increment cache hit/miss metrics.
- `services/model_service.py` – set active models gauge.
- `requirements.txt` – add `prometheus-client`, `python-json-logger`.
- `tests/test_metrics.py` – (optional) simple test.

### Step 6.1 – Define Metrics

**File**: `services/metrics_service.py`

```python
from prometheus_client import Counter, Histogram, Gauge, generate_latest, REGISTRY
import time

REQUEST_COUNT = Counter('http_requests_total', 'Total HTTP requests', ['method', 'endpoint', 'status'])
REQUEST_LATENCY = Histogram('http_request_duration_seconds', 'HTTP latency', ['method', 'endpoint'])
ERROR_COUNT = Counter('http_errors_total', 'HTTP errors', ['method', 'endpoint', 'status'])
CACHE_HIT = Counter('cache_hits_total', 'Cache hits', ['model_version'])
CACHE_MISS = Counter('cache_misses_total', 'Cache misses', ['model_version'])
ACTIVE_MODELS = Gauge('active_models_count', 'Number of active models')

# Helper functions to increment and to generate metrics
def get_metrics(): return generate_latest(REGISTRY)
```

### Step 6.2 – Metrics Middleware

**File**: `middleware/metrics_middleware.py`

```python
from starlette.middleware.base import BaseHTTPMiddleware
from starlette.requests import Request
from starlette.responses import Response
from app.services.metrics_service import REQUEST_COUNT, REQUEST_LATENCY, ERROR_COUNT
import time

class MetricsMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request: Request, call_next):
        start = time.time()
        response = await call_next(request)
        duration = time.time() - start
        method, endpoint = request.method, request.url.path
        status = response.status_code
        REQUEST_COUNT.labels(method, endpoint, status).inc()
        REQUEST_LATENCY.labels(method, endpoint).observe(duration)
        if status >= 400:
            ERROR_COUNT.labels(method, endpoint, status).inc()
        return response
```

### Step 6.3 – Correlation ID Middleware

**File**: `middleware/correlation_id.py`

```python
import uuid, contextvars
from starlette.middleware.base import BaseHTTPMiddleware
from starlette.requests import Request

correlation_id_var = contextvars.ContextVar('correlation_id', default=None)

class CorrelationIdMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request: Request, call_next):
        corr_id = request.headers.get("X-Correlation-ID") or str(uuid.uuid4())
        token = correlation_id_var.set(corr_id)
        request.state.correlation_id = corr_id
        response = await call_next(request)
        response.headers["X-Correlation-ID"] = corr_id
        correlation_id_var.reset(token)
        return response
```

### Step 6.4 – Structured Logging

**File**: `services/logging_service.py`

```python
import logging, sys
from pythonjsonlogger import jsonlogger
from app.middleware.correlation_id import correlation_id_var

class CorrelationIdFilter(logging.Filter):
    def filter(self, record):
        record.correlation_id = correlation_id_var.get() or "no-id"
        return True

def setup_logging():
    logger = logging.getLogger()
    handler = logging.StreamHandler(sys.stdout)
    formatter = jsonlogger.JsonFormatter(
        fmt='%(asctime)s %(name)s %(levelname)s %(correlation_id)s %(message)s',
        rename_fields={'levelname': 'severity', 'asctime': 'timestamp'}
    )
    handler.setFormatter(formatter)
    handler.addFilter(CorrelationIdFilter())
    logger.addHandler(handler)
    logger.setLevel(logging.INFO)
    return logger
```

### Step 6.5 – Integrate in `main.py`

```python
from fastapi import FastAPI, Response
from app.middleware.correlation_id import CorrelationIdMiddleware
from app.middleware.metrics_middleware import MetricsMiddleware
from app.services.logging_service import setup_logging
from app.services.metrics_service import get_metrics

setup_logging()

app = FastAPI(title="ModelForge", version="1.0.0")
app.add_middleware(CorrelationIdMiddleware)
app.add_middleware(MetricsMiddleware)

# ... include routers ...

@app.get("/metrics")
async def metrics():
    return Response(content=get_metrics(), media_type="text/plain")
```

### Step 6.6 – Cache Metrics in Inference Service

In `services/inference_service.py`, after cache check:

```python
from app.services.metrics_service import cache_hit, cache_miss

# inside predict:
if cached_prediction is not None:
    cache_hit(selected_version)
    return ...
cache_miss(selected_version)
```

### Step 6.7 – Active Models Gauge

In `services/model_service.py`, after loading models:

```python
from app.services.metrics_service import set_active_models

def load_models(self):
    # ... load models ...
    set_active_models(len(self.loaded_models))
```

### Step 6.8 – Update Requirements and Docker

Add to `requirements.txt`:
```
prometheus-client
python-json-logger
```

**Run** `pip install -r requirements.txt`.

---

## 7. Final Project Structure

After all milestones, the repository looks like this:

```
api/
  admin.py                  # Admin endpoints (protected)
  prediction.py             # Prediction endpoint (protected)
  trafic_router.py          # (legacy)
db/
  models.py                 # SQLAlchemy ORM (completed)
  session.py                # DB connection setup
middleware/
  api_key_auth.py           # API key validation
  rate_limit.py             # Rate limiter dependency
  metrics_middleware.py     # Prometheus HTTP metrics
  correlation_id.py         # Correlation ID middleware
models/
  train/train.py
  iris_model.pkl
repositories/
  model_repository.py       # PostgreSQL CRUD
schemas/
  model.py                  # Admin schemas (including responses)
  prediction.py             # Prediction schemas
services/
  cache_service.py          # Redis cache
  inference_service.py      # Orchestration + cache integration
  model_service.py          # Model loading/prediction
  traffic_router.py         # Weighted router
  metrics_service.py        # Prometheus definitions
  logging_service.py        # JSON logger setup
tests/
  conftest.py               # Dependency overrides for auth/rate-limit
  test_admin_api.py
  test_api_key_auth.py
  test_cache_service.py
  test_inference_service.py
  test_model_service.py
  test_prediction.py
  test_rate_limit.py
  test_traffic_router.py
  test_metrics.py           # (optional) simple metrics test
docker-compose.yml          # PostgreSQL, Redis, API
Dockerfile
main.py                     # FastAPI app with middlewares
requirements.txt
.env.example
```

---

## 8. Running and Testing the Application

### Environment Variables

Create a `.env` file with:

```
POSTGRES_HOST=localhost       # or 'db' when using Docker
POSTGRES_PORT=5432
POSTGRES_USER=your_user
POSTGRES_PASSWORD=your_pass
POSTGRES_DB=modelforge
REDIS_HOST=localhost          # or 'redis' in Docker
REDIS_PORT=6379
REDIS_DB=0
MODELFORGE_API_KEY=your-secret-key
RATE_LIMIT_PER_MINUTE=5
```

### Using Docker Compose (recommended)

```bash
docker-compose up -d
```

This starts PostgreSQL, Redis, and the FastAPI app. The API will be available at `http://localhost:8000`.

### Running Tests

All tests are written with `pytest`. They use the `conftest.py` overrides to bypass authentication and rate limiting, so they run without needing to send headers.

```bash
pytest tests/ -v
```

To run a specific test file:

```bash
pytest tests/test_admin_api.py -v
```

### Manual API Testing

Use `curl` or Postman.

**Register a model** (requires API key header):
```bash
curl -X POST http://localhost:8000/admin/models \
  -H "X-API-Key: your-secret-key" \
  -H "Content-Type: application/json" \
  -d '{"name":"iris","version":"1.0.0","artifact_path":"models/iris_model.pkl","status":"active","traffic_weight":100}'
```

**Predict**:
```bash
curl -X POST http://localhost:8000/predict \
  -H "X-API-Key: your-secret-key" \
  -H "Content-Type: application/json" \
  -d '{"sepal_length":5.1,"sepal_width":3.5,"petal_length":1.4,"petal_width":0.2}'
```

**Metrics** (no auth):
```bash
curl http://localhost:8000/metrics
```

---

## 9. Conclusion and Next Steps

we now have a fully functional ModelForge platform with:

- Model registry (CRUD, traffic weights, rollback)
- Weighted traffic routing
- Prediction cache (Redis)
- API key authentication
- Rate limiting
- Prometheus metrics
- Structured JSON logging with correlation IDs

The codebase is well-tested and ready to be extended.