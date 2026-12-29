# ShopGenie AI — System Architecture & Implementation Plan (Phase 0)

> **Tagline:** Your Store. Your Data. Your AI Employee.

---

## 1. Requirements Analysis & Core Architectural Decisions

ShopGenie AI is a multi-tenant AI business operating system for small Indian retail businesses (grocery, electronics, pharmacy, supermarkets) using **INR (₹)** as the financial currency.

### Key Architectural Principles
1. **PostgreSQL as Source of Truth:** All transactional data (inventory, sales, suppliers, purchase orders, users, audit logs) lives in PostgreSQL with strict `business_id` tenant isolation. ChromaDB is strictly for unstructured/semi-structured document RAG—never the primary inventory database.
2. **Human-in-the-Loop Safety Gate:** Autonomous agents can analyze, forecast, retrieve documents, and draft purchase orders or supplier enquiries, but **never** execute external/high-risk mutations (sending supplier messages, placing POs, changing selling prices, deleting records) without explicit shopkeeper approval recorded in `AuditLogs`.
3. **Zero Fabricated Data:** All AI responses must cite real SQL query tool outputs or RAG document chunks. Missing external integrations (e.g., email/WhatsApp/payment gateway) use clearly labeled development adapters.
4. **Multilingual Support:** Conversational interface supports **English, Hindi, and Marathi**.

---

## 2. System Architecture

```mermaid
flowchart TB
    UI["React + TypeScript + Tailwind UI\n(Recharts, Lucide, Dark/Light Theme)"]
    API["FastAPI Backend\n(Auth, RBAC, Tenant Isolation, Rate Limiting)"]
    LG["LangGraph Multi-Agent Orchestrator\n(Inventory, Sales, Supplier, Forecast, Strategy)"]
    RAG["RAG Knowledge Engine\n(PyPDF/Docx/CSV/XLSX -> Chunking -> Embeddings)"]
    ML["Forecasting Engine\n(Moving Avg, Exp Smoothing, RF, XGBoost)"]
    PG[("PostgreSQL\n17 Relational Models")]
    CH[("ChromaDB\nMetadata-Filtered Vectors")]
    RD[("Redis\nCache & Background Jobs")]
    LLM["LLM Provider\n(Gemini API / OpenAI API)"]

    UI <-->|"REST + SSE/WS"| API
    API --> PG
    API --> RD
    API --> LG
    LG <--> LLM
    LG -->|"SQL Tools"| PG
    LG -->|"Hybrid Search"| RAG
    LG -->|"Predictions"| ML
    RAG --> CH
    ML --> PG
```

---

## 3. Database Schema (17 Models)

Every business-scoped table includes `business_id` (FK → `businesses.id`) and composite indexes for strict tenant isolation.

| Model | Key Fields & Relationships | Purpose |
| :--- | :--- | :--- |
| **Users** | `id`, `email`, `hashed_password`, `full_name`, `role` (`owner`/`manager`/`staff`), `business_id`, `is_active` | Authentication & RBAC |
| **Businesses** | `id`, `name`, `category`, `currency` (`INR`), `timezone`, `preferred_language` (`en`/`hi`/`mr`), `is_demo` | Multi-tenant store profile |
| **Categories** | `id`, `business_id`, `name`, `description` | Product categorization |
| **Products** | `id`, `business_id`, `category_id`, `sku` (unique per business), `name`, `unit`, `purchase_price`, `selling_price`, `is_active` | Master product catalog |
| **Inventory** | `id`, `business_id`, `product_id` (1:1), `quantity_available`, `min_stock_level`, `reorder_quantity`, `last_restock_at`, `updated_at` | Real-time stock & thresholds |
| **Sales** | `id`, `business_id`, `order_number`, `total_amount`, `estimated_cost`, `sold_at`, `payment_method` | Sales header records |
| **SaleItems** | `id`, `business_id`, `sale_id`, `product_id`, `quantity`, `unit_price`, `unit_cost`, `line_total` | Line-level sales for analytics & ML |
| **Suppliers** | `id`, `business_id`, `name`, `contact_person`, `email`, `phone`, `lead_time_days`, `rating` | Supplier directory |
| **SupplierProducts** | `id`, `business_id`, `supplier_id`, `product_id`, `unit_price`, `is_available`, `last_quoted_at` | Supplier price comparison |
| **PurchaseOrders** | `id`, `business_id`, `supplier_id`, `po_number`, `status` (`draft`/`pending_approval`/`approved`/`sent`/`received`/`rejected`), `total_amount`, `created_by_ai`, `approved_by` | Replenishment & approval workflow |
| **PurchaseOrderItems** | `id`, `business_id`, `purchase_order_id`, `product_id`, `quantity`, `unit_price`, `line_total` | PO line items |
| **Documents** | `id`, `business_id`, `filename`, `file_type`, `doc_category`, `chunk_count`, `status`, `uploaded_at` | RAG document registry |
| **Conversations** | `id`, `business_id`, `user_id`, `title`, `language`, `created_at` | AI Assistant sessions |
| **Messages** | `id`, `business_id`, `conversation_id`, `role`, `content`, `tool_calls_json`, `citations_json`, `created_at` | Chat history & citations |
| **AgentTasks** | `id`, `business_id`, `conversation_id`, `agent_name`, `task_type`, `status`, `input_json`, `output_json`, `error_message` | Execution logs & UI activity |
| **AutomationRules** | `id`, `business_id`, `name`, `trigger_type`, `condition_json`, `action_type`, `requires_approval`, `is_enabled` | Automation Centre rules |
| **AuditLogs** | `id`, `business_id`, `user_id`, `actor_type` (`user`/`ai_agent`), `action`, `entity_type`, `entity_id`, `details_json`, `created_at` | Immutable compliance trail |

---

## 4. LangGraph Multi-Agent Workflow

```mermaid
flowchart LR
    U["Shopkeeper Request"] --> O["Orchestrator Agent"]
    O -->|"Stock Check"| INV["Inventory Agent"]
    O -->|"Trends & Revenue"| SAL["Sales Analyst Agent"]
    O -->|"Demand & Intervals"| FCT["Demand Forecasting Agent"]
    O -->|"Prices & Draft PO"| SUP["Supplier Agent"]
    O -->|"Promotions & Plans"| STR["Business Strategy Agent"]
    INV & SAL & FCT & SUP & STR --> O
    O -->|"Needs Mutation?"| GATE{"Human Approval Gate"}
    GATE -->|"Yes (PO / Message / Price)"| APPR["Approval Card in UI"]
    APPR -->|"Approved"| EXEC["Authorized Adapter + AuditLog"]
    GATE -->|"No (Read / Analysis)"| RESP["Consolidated Cited Response"]
```

### Replenishment Scenario Flow
1. **Inventory Agent** detects `quantity_available < min_stock_level`.
2. **Sales Analyst Agent** computes 7d/30d velocity and revenue impact.
3. **Demand Forecasting Agent** estimates next 14d–30d demand with prediction intervals.
4. **Supplier Agent** compares `SupplierProducts` prices and lead times.
5. **Orchestrator Agent** calculates recommended reorder quantity and creates a `PurchaseOrder` with `status = 'pending_approval'`.
6. **Approval Card** is surfaced in Overview & AI Assistant; external dispatch + inventory update only happen after explicit shopkeeper confirmation.

---

## 5. Project Folder Structure

Located at `C:\Users\patil\.gemini\antigravity\scratch\shopgenie-ai`:

```text
shopgenie-ai/
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── core/          # config.py, security.py, database.py, logging.py
│   │   ├── models/        # 17 SQLAlchemy models
│   │   ├── schemas/       # Pydantic v2 request/response schemas
│   │   ├── api/           # FastAPI routers (auth, inventory, sales, suppliers, po, rag, agents, etc.)
│   │   ├── services/      # Business logic, demo data seeder, adapters
│   │   ├── agents/        # LangGraph orchestrator + 5 specialized agents + tools
│   │   ├── rag/           # Document loaders, chunking, embeddings, ChromaDB hybrid search
│   │   └── ml/            # Moving avg, exp smoothing, RF, XGBoost forecasting
│   ├── tests/
│   ├── requirements.txt
│   └── Dockerfile
├── frontend/
│   ├── src/
│   │   ├── components/    # Reusable UI, ThemeProvider, ApprovalCard, AgentBadge
│   │   ├── pages/         # 10 main navigation views
│   │   ├── services/      # Typed API client
│   │   ├── types/         # TypeScript interfaces
│   │   └── App.tsx
│   ├── package.json
│   └── Dockerfile
├── docker-compose.yml
├── .env.example
└── README.md
```

---

## 6. Dependencies & Environment Requirements

- **Backend:** `fastapi`, `uvicorn`, `sqlalchemy`, `psycopg2-binary` (or `psycopg[binary]`), `alembic`, `pydantic`, `pydantic-settings`, `python-jose[cryptography]`, `passlib[bcrypt]`, `redis`, `langchain`, `langgraph`, `langchain-google-genai` / `langchain-openai`, `chromadb`, `sentence-transformers`, `pypdf`, `python-docx`, `openpyxl`, `pandas`, `numpy`, `scikit-learn`, `xgboost`, `pytest`, `httpx`.
- **Frontend:** `react`, `react-dom`, `typescript`, `tailwindcss`, `recharts`, `lucide-react`, `react-router-dom`.
- **Environment Variables (`.env.example`):** `DATABASE_URL`, `REDIS_URL`, `JWT_SECRET_KEY`, `GEMINI_API_KEY` (or `OPENAI_API_KEY`), `CHROMA_PERSIST_DIR`, `CORS_ORIGINS`.

---

## 7. Phased Build Plan

1. **Phase 1: Foundation** — Folder structure, FastAPI + SQLAlchemy + 17 models, JWT Auth + RBAC, 100-product/10-supplier/6-month INR demo seeder, React + Tailwind + Dark/Light shell + Overview skeleton.
2. **Phase 2: Business Management** — Inventory, Sales Analytics (Recharts), Suppliers, Purchase Orders + human approval workflow.
3. **Phase 3: Generative AI** — Gemini/OpenAI integration, AI Assistant chat, conversation history, multilingual prompts (EN/HI/MR), real SQL tool calling.
4. **Phase 4: RAG Knowledge Engine** — Multi-format upload (PDF/CSV/XLSX/TXT/DOCX), chunking, embeddings, ChromaDB with `business_id` metadata filtering, hybrid search, source citations.
5. **Phase 5: Autonomous Agents** — LangGraph Orchestrator + 5 specialized agents, live agent activity indicators, end-to-end replenishment approval workflow.
6. **Phase 6: Intelligence** — Demand forecasting (Moving Avg, Exp Smoothing, RF, XGBoost) with holdout evaluation & confidence intervals, Automation Centre.
7. **Phase 7: Production Readiness** — Rate limiting, security hardening, comprehensive test suite, Docker Compose, deployment docs.
