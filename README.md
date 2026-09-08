# Yuvaraj M — Enterprise AI Architect

I design and build enterprise AI systems. Not prototypes — the full stack: gateway, agent layer, data federation, knowledge retrieval, and governance.

Most AI demos stop at the model. I build what comes before and after it.

---

## What I'm building

### NexusIQ — Enterprise AI Architecture Simulator
A full-stack platform that makes every layer of an enterprise agentic system visible and interactive.

→ [github.com/yuviim/nexusiq](https://github.com/yuviim/nexusiq)

### NexusRetail — End-to-End AWS Retail Platform
A multi-tenant inventory and order-management platform with AI invoice reconciliation, designed, deployed, and operated solo in a real AWS account — not just architected on paper.

- VPC network isolation across two AZs, ECS Fargate behind an ALB, RDS Postgres in a private subnet
- Cognito auth with tenant-scoped access
- Textract-based invoice extraction with fuzzy PO matching and human-in-the-loop review
- AWS WAF tuned from real false positives, two independent GitHub Actions CI/CD pipelines

→ [github.com/yuviim/nexusretail](https://github.com/yuviim/nexusretail)

### Convoy — Fleet Re-Optimization on Exasol Personal
A local-first fleet re-optimization demo — no cloud account required. Closing a road triggers a real in-database re-optimization UDF; live vehicle position is federated from MongoDB into Exasol through a Virtual Schema.

- In-database re-optimization UDF (Hungarian algorithm via scipy)
- Live MongoDB → Exasol federation via `exasol-mongodb-vs`
- XGBoost demand model trained on real NYC TLC trip data
- Leaflet frontend with live OSRM road-following routes, plus a schema-scaffolded analytics dashboard

→ [github.com/yuviim/convoy](https://github.com/yuviim/convoy)

**All three, with architecture, trade-offs, and demos → [yuvarajai.com/independent-projects](https://yuvarajai.com/independent-projects)**

---

## Stack I work with

**Agent layer** — LangGraph · FastMCP · LangChain
**Data** — Exasol · Snowflake · MySQL · MongoDB · ChromaDB · S3/Parquet
**Backend** — FastAPI · Python
**Frontend** — React · Vite
**Cloud & Infra** — AWS · Azure · Terraform
**Auth** — Azure AD SSO · MSAL · Cognito
**Models** — Anthropic Claude · OpenAI

---

## Other work

- **yuvi-multiagent-architect** — multi-agent coordination patterns
- **CompanyMatchingAgent** — agent that matches companies against criteria using live data
- **NewsletterAgent** — autonomous content agent
- **RagChatbot** — RAG pipeline over enterprise documents
- **ai-system-design-portfolio** — system design work

---

## Writing & content

I document what I build — architecture decisions, trade-offs, what broke and why.

- 📺 [YouTube — Yuvaraj: AI & Data Platforms](https://www.youtube.com/@yuvarajplatforms/videos) — distributed query systems, data federation, RAG pipelines, AI execution models, lakehouse platforms, and enterprise AI systems, broken down
- 💼 [LinkedIn — Yuvaraj M](https://linkedin.com/in/yuvim) — architecture posts
- ✍️ Medium — deep-dive articles for each episode

---

## Background

Senior ML Architect at Exasol. Previously built AI platforms, data pipelines, and ML systems across banking, retail, and enterprise software.

Based in India. Open to enterprise AI architect roles in Europe.

I build things that work, document why they work that way, and make the architecture visible. That's the whole idea.
