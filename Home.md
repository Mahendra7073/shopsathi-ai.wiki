# ShopSathi AI — Documentation Wiki

> **"Smart Shopping. Better Choices."**
> *An AI-powered Indian e-commerce platform, intelligent shopping assistant, and customer support system built as a **B.Tech CSE Minor Project** at **MBM University, Jodhpur**.*

**Developers:** Mahendra Gurjar (`24UCSE4018`) & Kailash (`24UCSE4014`)
**Repository:** [https://github.com/Mahendra7073/shopsathi-ai](https://github.com/Mahendra7073/shopsathi-ai) (`main` branch) · **Live App:** [https://shopsathi-ai.onrender.com/app/](https://shopsathi-ai.onrender.com/app/)

![ShopSathi AI Super Admin & Storefront](https://raw.githubusercontent.com/Mahendra7073/shopsathi-ai/main/docs/project-showcase/01-storefront-home.png)
*ShopSathi AI Storefront (`#/`) — `100` products, grounded Gemini assistant, functional COD & `DEMO_ONLY` simulator.*

---

## Navigation Directory

### 1. Project Foundation & Architecture
- [Project Overview](Project-Overview) — Scope, objectives, implemented capabilities, and technology stack
- [Problem Statement](Problem-Statement) — Gaps in traditional retail storefronts and ungrounded chatbots
- [Solution Architecture](Solution) — Engineering approach combining deterministic commerce and grounded AI
- [System Architecture](System-Architecture) — 3-tier architecture, request lifecycle, and Mermaid topology

### 2. Application Layers & Data Model
- [Frontend Architecture](Frontend) — Vite + Vanilla ES6 SPA (`15` routes), state store, catalog UI, and XSS safety
- [Backend Architecture & API](Backend-API) — `16` FastAPI routers, Pydantic v2 contracts, and OpenAPI docs
- [Database Schema & ERD](Database) — `34` SQLAlchemy tables, composite indexes, Mermaid ERD, and idempotent seeding
- [Authentication & Security](Security) — bcrypt, HS256 JWT, 15-role/31-permission RBAC, audit logs, and rate limiting

### 3. E-Commerce, AI & Operations Modules
- [Cart, Checkout & Order Lifecycle](Order-and-Return-Workflow) — Atomic stock locking, cancellations, and 7-day return policy
- [COD & Demo Payment Architecture](COD-and-Demo-Payment) — Functional Cash on Delivery vs. isolated `DEMO MODE` simulation
- [Support & Disabled WhatsApp Foundation](Support-and-Escalation-Workflow) — Support tickets, Tier-2 escalation, and postponed Kipps.AI adapter
- [Admin Dashboard & Inventory](Admin-Dashboard-and-Inventory) — RBAC portal, SKU CRUD, stock updates, COD collection, and AI Insights

### 4. Gemini AI & Voice Companions
- [AI Architecture Overview](AI-Agents) — Server-side Google Gemini + deterministic fallback hybrid design
- [AI Functions & Endpoints](AI-Functions) — `/ai/chat`, `/ai/recommendations`, `/ai/compare`, and isolated memory
- [Multilingual Chat Agent](Chat-Agent) — English, Hindi, and Hinglish NLP + DB-grounded product cards
- [Voice Assistant](Voice-Agent) — W3C Web Speech API, spoken ID formatting, and acoustic mutex lock

### 5. Setup, Verification, Limitations & Academic Defense
- [Getting Started & Local Development](Local-Development) — Prerequisites, `.env` setup, DB seeding, and local startup
- [Demo Scenarios](Demo-Scenarios) — Verified evaluation accounts and pre-seeded test orders (`ORD1001`–`ORD1052`)
- [Testing & Verification](Testing-and-Verification) — `247 / 247` checks across Pytest, Smoke, AI QA, and Playwright E2E
- [Project Documentation](https://github.com/Mahendra7073/shopsathi-ai/blob/main/docs/PROJECT_DOCUMENTATION.md) · [Live Demo Guide](https://github.com/Mahendra7073/shopsathi-ai/blob/main/docs/DEMO_GUIDE.md) · [PPT Deck Outline](https://github.com/Mahendra7073/shopsathi-ai/blob/main/docs/PPT_CONTENT.md) · [Final QA Report](https://github.com/Mahendra7073/shopsathi-ai/blob/main/docs/FINAL_QA_REPORT.md)
- [Deployment Guide](Deployment) — Render (`render.yaml`), Docker (`Dockerfile`), and production environment setup
- [Troubleshooting](Troubleshooting) — Fixes for common setup, auth, Gemini fallback, and SQLite lock issues
- [Limitations & Future Scope](Future-Scope) — Payment deferral, postponed WhatsApp, and scaling roadmap
- [Academic Documentation & Viva Prep](Academic-and-Viva) — Links to the `11`-document minor project & viva preparation package

> **Note:** Also inspect the root [`README.md`](https://github.com/Mahendra7073/shopsathi-ai/blob/main/README.md) and [`docs/academic-submission/`](https://github.com/Mahendra7073/shopsathi-ai/blob/main/docs/academic-submission/01_PROJECT_ABSTRACT.md).
