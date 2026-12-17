# Luis Felipe García

**AI Engineer & Full Stack Developer** · Mexico City (UTC−6) · Overlap with US time zones

[Portfolio](https://www.feligarcia.site/en) · [LinkedIn](https://www.linkedin.com/in/luis-felipe-garciarom/) · [fell.gar20@gmail.com](mailto:fell.gar20@gmail.com)

I build web applications and AI agents with Python, TypeScript and Go. When I design an agent, I start with a question. **What evidence does it need to act, and when should it ask a person for help?**

At **Kunzapp**, I work with Product to define requirements, make architecture decisions and ship features across the frontend, Go services and event-driven AWS workflows. The Go and PostgreSQL services I built cut average API response time by **25%**. I also built and maintain a Vue.js Chrome extension used by **1,000+ active users**.

I have over three years of full stack engineering experience. My earlier work in data analysis and project management still shapes how I design software, especially when a team needs to understand the evidence behind a recommendation.

## Selected independent projects

### [OpsPilot AI](https://github.com/fellgar246/project-opspilot-nextjs-fastapi) · Incident investigation

What should an agent report when the evidence points to two equally plausible causes?

OpsPilot investigates incidents, proposes hypotheses and drafts postmortems for human review. I built a **30-case evaluation suite** that tests how the agent handles ambiguous signals, missing evidence, unknown root causes and prompt injection. Langfuse traces let me inspect the decisions behind a failed case alongside service logs and metrics.

`Python` `FastAPI` `LangGraph` `Langfuse` `Next.js` `OpenTelemetry` `Prometheus` `Grafana` `Loki`

### [AgentTrust](https://github.com/fellgar246/agenttrust) · AI agent evaluation in CI

An agent passes 12 out of 12 trials. Is that enough evidence to ship?

I built a Python CLI that runs adversarial tests against agents in an isolated Docker environment. It reports confidence intervals alongside pass rates. The **CI check can block a release even when every trial passes** if the sample is too small to support the required reliability threshold.

`Python` `LangGraph` `Docker` `GitHub Actions`

### [DataPulse AI](https://github.com/fellgar246/datapulseai) · Data incident response

DataPulse detects data quality issues, investigates the cause and proposes a fix. A reviewer can inspect a dry run and a rollback plan before approving any changes. I evaluated the workflow across **21 isolated incident replays**.

`LangGraph` `Dagster` `dbt` `DuckDB` `Docker Compose`

### [LegalMove Pro](https://github.com/fellgar246/legalmove-pro) · Contract amendment review

I built an asynchronous workflow that compares a contract amendment with the original agreement. A background worker processes documents through Azure Service Bus and returns structured changes and risk flags for a reviewer. A mock mode lets developers run the workflow without paying for model calls.

`Go` `Next.js` `PostgreSQL` `OpenAI` `Azure Container Apps` `Blob Storage` `Service Bus` `Terraform`

### [QuantumGuard AI](https://github.com/fellgar246/quantumguard-ai) · Post-quantum cryptography readiness

I built a local workspace for assessing cryptographic migration readiness and reviewing migration plans. Each approval is tied to the **hash of the exact revision** a person reviewed. Editing the plan invalidates that approval. The workspace includes 14 security controls that run offline.

`FastAPI` `Go` `pgvector` `CycloneDX` `Docker Compose`

## Technical skills

- **Languages** · Python, TypeScript, JavaScript, Go, SQL
- **AI engineering** · LangGraph, LangChain, OpenAI, Azure OpenAI, retrieval-augmented generation (RAG), structured outputs, LLM evaluation, guardrails, human-in-the-loop workflows
- **Frontend** · React, Next.js, Vue.js, Chrome extensions, Jest, Vitest
- **Backend and data** · FastAPI, Node.js, REST APIs, PostgreSQL, DynamoDB, Redis, pgvector, Dagster, dbt, DuckDB
- **Cloud and delivery** · AWS Lambda, SQS, Azure Container Apps, Blob Storage, Service Bus, Docker, Terraform, GitHub Actions, CI/CD
- **Observability** · Langfuse, OpenTelemetry, Prometheus, Grafana, Loki

## Get in touch

I'm open to **AI Engineer, AI Product Engineer and Full Stack Engineer** roles, remote or hybrid in Mexico City. I work in Spanish (native) and English (C1).

[Email me](hola@feligarcia.site) · [Connect on LinkedIn](https://www.linkedin.com/in/luis-felipe-garciarom/)
