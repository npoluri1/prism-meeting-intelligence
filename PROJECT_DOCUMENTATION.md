# meeting-notes - Technical Documentation

## 1. Project Overview & Business Goal

**Prism — Universal Meeting Intelligence Platform**

**Business Goal:** Deliver a production-grade AI platform with microservices architecture, real-time processing, comprehensive observability, and enterprise-grade security.

---

## 2. Architecture Diagram

```
+-------------------------------------------------------------------+
|                    API Gateway / Load Balancer                      |
|              Auth - Rate Limit - Routing                            |
+----------------------------------+--------------------------------+
                                   |
                   +---------------+---------------+
                   v                               v
+---------------------+                   +---------------------+
|  Microservices      |                   |  Infrastructure      |
|  API Endpoints      |                   |  Databases - Cache   |
|  Business Logic     |                   |  Message Queue       |
+---------------------+                   +---------------------+
```

---

## 3. Technology Stack & Tool Functionality

| Technology | Functionality |
|-----------|---------------|
| React | UI component library |
| PostgreSQL | Relational data persistence |
| Python | Core application logic and API development |
| Docker | Container runtime and packaging |
| TypeScript | Frontend user interface |
| FastAPI | High-performance Python API framework |
| Vite | Frontend build tool |
| Redis | In-memory caching and pub/sub |


---

## 4. Main Components

### Services
- ****
- ****


### Core Application Entry Point
```python
from __future__ import annotations

import logging
import os

from dotenv import load_dotenv

load_dotenv()

from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

from routers import auth, meetings
from routers.calendar import router as calendar_router
from routers.domains import router as domains_router
from routers.organizations import (
    action_items_router,
    analytics_router,
    router as organizations_router,
    templates_router,
)
from routers.chat import router as chat_router
from routers.webhooks import router as webhooks_router
from routers.enterprise import router as enterprise_router

```

---

### Key Functions

**backend/worker.py**: , , , 

**backend/routers/webhooks.py**: , , , , , , 

**backend/services/slack_service.py**: , 

**backend/routers/domains.py**: , 

**backend/services/storage_service.py**: , , , 

**backend/routers/organizations.py**: , , , , , , , , , , , 

**backend/routers/meetings.py**: , , , , , , , 


---


---

## 5. API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /api/v1/meeting-notes/process | Process input data |
| GET | /api/v1/meeting-notes/status | System health status |
| POST | /api/v1/meeting-notes/predict | Generate predictions |


---

## 6. Build & Deploy Process

### Prerequisites
- Python 3.11+
- Docker Desktop (for containerized deployment)

### Local Development
```powershell
# Setup
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt

# Run
uvicorn main:app --reload --port 8000
```

### Docker Deployment
```yaml
# File: docker-compose.yml
# Production-like compose. Builds optimised images with no hot reload.
# Usage: docker compose up --build

services:
  backend:
    build:
      context: .
      dockerfile: docker/backend.Dockerfile
    env_file:
      - .env
    expose:
      - "8000"
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/"]
      interval: 30s
      timeout: 10s
      retries: 3

  frontend:
    build:
      context: .
      dockerfile: docker/frontend.Dockerfile
      args:
        VITE_SUPABASE_URL: ${VITE_SUPABASE_URL}
        VITE_SUPABASE_ANON_KEY: ${VITE_SUPABASE_ANON_KEY}
        # Empty string forces relative-path API calls so nginx proxies /api/ to backend.
        # Do NOT set this to http://localhost:8000 — the backend port is not exposed in prod.
        VITE_API_URL: ""
```

```bash
# Build and run
docker build -t meeting-notes .
docker run -p 8000:8000 meeting-notes
```

### Production Checklist
- [ ] Configure environment variables
- [ ] Enable SSL/TLS
- [ ] Set up monitoring (Prometheus/Grafana)
- [ ] Configure health checks
- [ ] Enable structured logging
- [ ] Deploy behind reverse proxy

---

## 7. Testing Steps

### Unit Tests
```python
import pytest
from httpx import AsyncClient, ASGITransport
from main import app

@pytest.mark.asyncio
async def test_health():
    transport = ASGITransport(app=app)
    async with AsyncClient(transport=transport, base_url="http://test") as client:
        resp = await client.get("/health")
        assert resp.status_code == 200
        assert resp.json()["status"] == "healthy"
```

### Integration Tests
```bash
# Run all tests
pytest tests/ -v --cov=src --cov-report=term-missing

# Performance test
locust -f tests/locustfile.py --headless -u 100 -r 10
```

### Test Categories
| Test Type | Tool | Frequency |
|-----------|------|-----------|
| Unit | pytest | Every commit |
| Integration | pytest + docker | Every PR |
| API | httpx | Every PR |
| Performance | locust | Nightly |
| Security | bandit | Weekly |

---

## 8. Business Goals to Test

| Business Goal | Test Scenario | Success Criteria |
|---------------|---------------|------------------|
| Service Availability | Health endpoint check | 99.9% uptime |
| API Reliability | 1000 concurrent requests | < 1% error rate |
| Data Accuracy | Validate response quality | Output matches schema |
| Scalability | Ramp traffic 10x | < 5% error rate |
| Security | Unauthorized access attempt | All rejected with 401/403 |

---

## 9. Monitoring & Observability

- **Metrics:** Prometheus /metrics endpoint
- **Health:** GET /health - Service status and dependencies
- **Logs:** Structured JSON logging with correlation IDs
- **Tracing:** OpenTelemetry distributed tracing

---

*Documentation generated for meeting-notes*
