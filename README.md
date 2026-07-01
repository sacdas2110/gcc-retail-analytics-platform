# GCC Retail Analytics Platform

**Agentic AI retail analytics for a Dubai Retail Giant operating across GCC markets** (UAE, KSA, Kuwait, Qatar, Bahrain, Oman).

> *Every retail dataset, transaction feed, inventory snapshot, customer query, or analytics request is processed, analysed, enriched, and routed by specialised AI agents within seconds — producing actionable insights, forecasts, and retail briefs with zero analyst intervention.*

Based on: *Python, Generative AI & Agentic AI for GCC Retail Analytics — Practical Use Cases with Dubai Retail Giant Examples.*

## Architecture

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────────────────┐
│ Analyst Portal  │────▶│   API Gateway    │────▶│  Specialised AI Agents      │
│   (Next.js)     │     │   (FastAPI)      │     │  (FastAPI microservices)    │
└─────────────────┘     └────────┬─────────┘     └──────────────┬──────────────┘
                                   │                               │
                    ┌──────────────┼──────────────┐                │
                    ▼              ▼              ▼                ▼
              ┌──────────┐  ┌──────────┐  ┌──────────┐    ┌─────────────┐
              │ Keycloak │  │ Postgres │  │  Redis   │    │    Kafka    │
              │  (RBAC)  │  │  + PDPL  │  │  (cache) │    │  (events)   │
              └──────────┘  └──────────┘  └──────────┘    └─────────────┘
                    │              │                              │
                    ▼              ▼                              ▼
              Compliance     Qdrant (RAG)                   Agent Handoffs
              Governance     Ollama/vLLM                     Metabase
```

## Tech Stack

| Layer | Technology |
|-------|------------|
| Backend | FastAPI |
| Frontend | Next.js + Tailwind CSS |
| Database | PostgreSQL + pgcrypto |
| Cache | Redis |
| Vector DB | Qdrant |
| Message Bus | Kafka |
| Auth | Keycloak |
| LLM | Ollama / vLLM (Llama 3, Mistral) |
| Analytics | Metabase |
| Forecasting | Statsmodels ARIMA + Prophet |
| ML | Scikit-Learn, XGBoost, LightGBM |

## Monorepo Structure

```
gcc-retail-analytics-platform/
├── packages/retail_core/          # Shared models, events, encryption, GCC context
├── services/
│   ├── api-gateway/
│   ├── data-ingestion-agent/
│   ├── retail-rag-agent/
│   ├── demand-forecasting-agent/
│   ├── customer-segmentation-agent/
│   ├── promotion-optimizer-agent/
│   ├── inventory-optimizer-agent/
│   ├── retail-briefing-generator/
│   └── compliance-governance/
├── web/analyst-portal/
├── infra/                         # docker-compose, k8s, keycloak, postgres, redis, kafka, qdrant
├── scripts/migrations/
└── docs/
```

## Quick Start

### Prerequisites

- Docker & Docker Compose
- Python 3.11+ (local dev)
- Node.js 20+ (frontend dev)

### Run the full stack

```bash
cd infra
docker compose up -d
```

### Run database migrations

```bash
pip install psycopg2-binary
export DATABASE_URL_SYNC=postgresql://retail_admin:changeme@localhost:5432/gcc_retail
python scripts/migrations/run_migrations.py
```

### Initialize Qdrant collections

```bash
pip install -e packages/retail_core qdrant-client
python scripts/utilities/init_qdrant.py
```

### Pull LLM model (Ollama)

```bash
docker exec -it infra-ollama-1 ollama pull llama3
```

### Access points

| Service | URL |
|---------|-----|
| Analyst Portal | http://localhost:3000 |
| API Gateway | http://localhost:8000 |
| Keycloak | http://localhost:8080 (admin/admin) |
| Metabase | http://localhost:3001 |
| Qdrant | http://localhost:6333 |

**Demo login:** `analyst@retail.ae` / `changeme`

## Agent Endpoints

| Agent | Endpoint | Description |
|-------|----------|-------------|
| Data Ingestion | `POST /ingest/file`, `POST /ingest/api` | CSV, PDF, XLSX, API → Qdrant + Kafka |
| Retail RAG | `POST /retail-rag` | Multi-document GCC retail intelligence |
| Demand Forecast | `POST /forecast-demand` | ARIMA + Prophet with Ramadan seasonality |
| Segmentation | `POST /segment-customers` | RFM, churn, loyalty uplift |
| Promotion Optimizer | `POST /optimize-promotion` | Multi-country discount simulation |
| Inventory Optimizer | `POST /optimize-inventory` | Reorder points, cross-border balancing |
| Briefing Generator | `GET /briefing/{brand_id}` | JSON + PDF retail briefs |
| Compliance | `POST /consent/verify`, `GET /audit` | PDPL governance |

Via API Gateway: `http://localhost:8000/{service-key}/{path}`

## Event-Driven Orchestration

Kafka topics:

- `retail.data.ingested` — triggers downstream analytics agents
- `retail.forecast.complete`
- `retail.segmentation.complete`
- `retail.promotion.optimized`
- `retail.inventory.optimized`
- `retail.briefing.generated`
- `retail.compliance.audit`
- `retail.agent.handoff` — inter-agent handoff protocol

## PDPL Compliance

- PII encryption (Fernet + PostgreSQL pgcrypto)
- Consent verification middleware
- Append-only audit logs
- Data minimisation jobs
- Keycloak RBAC (analyst, admin, compliance_officer, store_manager)
- GCC cross-border data transfer controls

## Documentation

- [Architecture](docs/architecture.md)
- [Agent Orchestration](docs/agent-orchestration.md)
- [GCC Retail Data Model](docs/data-model.md)
- [Developer Onboarding](docs/onboarding.md)

## License

MIT — Open source for GCC retail analytics community.
