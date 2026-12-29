# ShopGenie AI

> **Your Store. Your Data. Your AI Employee.**

ShopGenie AI is an AI-powered autonomous business management platform for local retailers, grocery stores, supermarkets, electronics shops, and pharmacies. It combines conversational AI (English, Hindi, Marathi), Retrieval-Augmented Generation (RAG), LangGraph multi-agent orchestration, demand forecasting, and human-in-the-loop approval workflows.

## Architecture Overview

- **Frontend:** React, TypeScript, Tailwind CSS, Recharts, Lucide Icons
- **Backend:** Python, FastAPI, Pydantic, SQLAlchemy, PostgreSQL, Redis
- **AI & Agents:** LangGraph, LangChain, Gemini / OpenAI API, Sentence Transformers
- **RAG Engine:** ChromaDB with `business_id` metadata isolation and hybrid search
- **ML Forecasting:** Pandas, NumPy, Scikit-learn, XGBoost (Moving Average, Exponential Smoothing, Random Forest, XGBoost)

See [ARCHITECTURE.md](./ARCHITECTURE.md) for the full system architecture, 17-table relational schema, and LangGraph agent workflow.

## Development Roadmap

- **Phase 0:** System Architecture, Database Schema & Project Scaffold *(Complete)*
- **Phase 1:** Foundation (Auth, RBAC, 17-model DB, 100-product INR demo seeder, UI shell)
- **Phase 2:** Business Management (Inventory, Sales Analytics, Suppliers, Purchase Orders)
- **Phase 3:** Generative AI (Multilingual AI Assistant, conversation history, SQL tool calling)
- **Phase 4:** RAG Knowledge Engine (PDF/CSV/XLSX/TXT/DOCX ingestion, ChromaDB, citations)
- **Phase 5:** Autonomous Agents (LangGraph Orchestrator + 5 specialized agents + approval gates)
- **Phase 6:** Intelligence (Demand forecasting with holdout evaluation, Automation Centre)
- **Phase 7:** Production Readiness (Security hardening, test suite, Docker deployment)
