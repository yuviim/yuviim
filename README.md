# Yuvaraj Muniyandi

Enterprise AI architect with 18 years in enterprise architecture, and a founding member of the Exasol India team in Chennai.

I build enterprise AI systems end to end: the gateway in front of the model, the agent layer, data federation across databases, retrieval and governance. Every project below runs, and each README explains the trade-offs I made and why.

## Featured projects

### NexusRetail: multi-tenant SaaS on AWS
An inventory and order management platform with an AI invoice reconciliation pipeline, built and operated in a real AWS account.
- Two-AZ VPC, ECS Fargate behind an ALB, RDS Postgres in private subnets, all defined in Terraform
- Cognito sign-in with tenant-scoped access
- Textract invoice extraction, fuzzy purchase order matching and a human review step
- AWS WAF tuned against real false positives, and two GitHub Actions CI/CD pipelines

[Code](https://github.com/yuviim/nexusretail) · [Live app](https://app.nexusretail.yuvarajai.com) · [Architecture walkthrough](https://youtu.be/K_kagA2orUU)

### FirstPass: healthcare claim denial prevention on Exasol
Scores every claim before it is submitted, so denials are prevented instead of appealed. The models run inside the database, so claim data never leaves it.
- XGBoost, LightGBM and scikit-learn models as in-database Python UDFs, tracked in MLflow and benchmarked at 10 million claims
- X12 837P and 835 file import, CARC and RARC denial codes, ICD-10 and CPT, FHIR R4
- Kafka streaming and Postgres EHR federation into Exasol
- Plain-English questions answered through the Exasol MCP server, with patient data out of reach

[Code](https://github.com/yuviim/claim-denial-prevention-engine)

### NexusIQ: enterprise agentic AI reference architecture
A full-stack platform that makes every layer of an enterprise AI agent visible and working: gateway, planner, tools, federation across Exasol, Snowflake and MySQL, retrieval and audit. It is also the basis of my YouTube series, Building Enterprise Agentic AI Systems.

[Code](https://github.com/yuviim/nexusiq)

### Convoy: fleet re-optimization on Exasol
Close a road on the map and an in-database UDF reassigns the fleet. Live vehicle positions come from MongoDB through an Exasol Virtual Schema, and an XGBoost model trained on NYC taxi data drives rebalancing.

[Code](https://github.com/yuviim/convoy)

Diagrams, demos and write-ups for each project are on [yuvarajai.com](https://yuvarajai.com).

## Exasol work
What I build in my Exasol role lives on my work account, [yuvi-ex](https://github.com/yuvi-ex). That includes persona-metrics, a Claude Code skill that builds a live Exasol dashboard from a role such as "CFO" instead of a list of metrics.

## Stack
- **Agents:** LangGraph, LangChain, FastMCP, Anthropic Claude, OpenAI
- **Data:** Exasol, Snowflake, PostgreSQL, MySQL, MongoDB, Kafka, ChromaDB, S3 and Parquet
- **ML:** XGBoost, LightGBM, scikit-learn, MLflow
- **Apps:** Python, FastAPI, Flask, React, Next.js, Plotly Dash
- **Cloud:** AWS, Azure, Terraform, GitHub Actions

## How I build
I use Claude Code as a pair programmer. The architecture, the cloud design and the trade-offs are my own, and I'm happy to walk through any part of these repos.

## Writing and video
- [YouTube](https://youtube.com/@yuvarajm): enterprise AI and data platforms, explained one layer at a time
- [LinkedIn](https://linkedin.com/in/yuvaraj-m): architecture notes and project updates

## Background
Before Exasol I worked on AI platforms, data pipelines and enterprise architecture at Accenture, EXL, Crayon Data, Applied Data Finance and Maveric Systems.

## Contact
Happy to talk about enterprise AI architecture. Message me on [LinkedIn](https://linkedin.com/in/yuvaraj-m).
