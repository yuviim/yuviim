## Yuvaraj M — Enterprise AI Architect

I design and build enterprise AI systems. Not prototypes — the full stack: gateway, agent layer, data federation, knowledge retrieval, and governance.

Most AI demos stop at the model. I build what comes before and after it.

### What I'm building

**NexusIQ — Enterprise AI Architecture Simulator**
A full-stack platform that makes every layer of an enterprise agentic system visible and interactive.

→ [github.com/yuviim/nexusiq](https://github.com/yuviim/nexusiq)

**NexusRetail — End-to-End AWS Retail Platform**
A multi-tenant inventory and order-management platform with AI invoice reconciliation, designed, deployed, and operated solo in a real AWS account — not just architected on paper.

- VPC network isolation across two AZs, ECS Fargate behind an ALB, RDS Postgres in a private subnet
- Cognito auth with tenant-scoped access
- Textract-based invoice extraction with fuzzy PO matching and human-in-the-loop review
- AWS WAF tuned from real false positives, two independent GitHub Actions CI/CD pipelines

→ [github.com/yuviim/nexusretail](https://github.com/yuviim/nexusretail)

**Convoy — Fleet Re-Optimization on Exasol Personal**
A local-first fleet re-optimization demo — no cloud account required. Closing a road triggers a real in-database re-optimization UDF; live vehicle position is federated from MongoDB into Exasol through a Virtual Schema.

- In-database re-optimization UDF (Hungarian algorithm via scipy)
- Live MongoDB → Exasol federation via exasol-mongodb-vs
- XGBoost demand model trained on real NYC TLC trip data
- Leaflet frontend with live OSRM road-following routes, plus a schema-scaffolded analytics dashboard

→ [github.com/yuviim/convoy](https://github.com/yuviim/convoy)

**FirstPass — Claim Denial Prevention Engine on Exasol Personal**
A local-first healthcare claims platform that scores every claim *before* it is submitted, so denials are prevented instead of appealed. The ML runs inside the database; the claims are never shipped out to a model service.

- Denial-risk, prior-auth and coding-accuracy models (XGBoost, LightGBM, scikit-learn) as in-database Python UDFs, served from BucketFS and tracked in MLflow — benchmarked at 10M claims
- Real healthcare standards: X12 5010 837P/835 file import, CARC/RARC denial codes, ICD-10/CPT, FHIR R4 with SMART Backend Services
- Real CMS reference data: NCCI procedure-to-procedure edits as a pre-submit guardrail, and Transparency in Coverage denial benchmarks
- EHR federation from Postgres and Kafka streaming into Exasol; a Dash app with Billing Manager, Coder and CFO views; Claude-drafted appeal letters with no PHI sent to the LLM

→ [github.com/yuviim/claim-denial-prevention-engine](https://github.com/yuviim/claim-denial-prevention-engine)

Architecture, trade-offs, and demos → [yuvarajai.com/independent-projects](https://yuvarajai.com/independent-projects)

### Stack I work with

**Agent layer** — LangGraph · FastMCP · LangChain
**Data** — Exasol · Snowflake · MySQL · MongoDB · PostgreSQL · Kafka · ChromaDB · S3/Parquet
**ML** — XGBoost · LightGBM · scikit-learn · MLflow
**Backend** — FastAPI · Python
**Frontend** — React · Vite · Plotly Dash
**Cloud & Infra** — AWS · Azure · Terraform
**Auth** — Azure AD SSO · MSAL · Cognito
**Models** — Anthropic Claude · OpenAI

### Other work

- **yuvi-multiagent-architect** — multi-agent coordination patterns
- **CompanyMatchingAgent** — agent that matches companies against criteria using live data
- **NewsletterAgent** — autonomous content agent
- **RagChatbot** — RAG pipeline over enterprise documents
- **ai-system-design-portfolio** — system design work

### Writing & content

I document what I build — architecture decisions, trade-offs, what broke and why.

- 📺 **YouTube** — Yuvaraj: AI & Data Platforms — distributed query systems, data federation, RAG pipelines, AI execution models, lakehouse platforms, and enterprise AI systems, broken down
- 💼 **LinkedIn** — Yuvaraj M — architecture posts
- ✍️ **Medium** — deep-dive articles for each episode

### Background

Senior ML Architect at Exasol. Previously built AI platforms, data pipelines, and ML systems across banking, retail, and enterprise software.

Based in India. Open to enterprise AI architect roles in Europe.

I build things that work, document why they work that way, and make the architecture visible. That's the whole idea.
