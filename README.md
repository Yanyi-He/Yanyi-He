# Yanyi He

I build backend and AI systems. I'm a Software Engineer Co-op at BMO, working on TypeScript/Node.js APIs on AWS and LLM agent services with Python, LangGraph and Amazon Bedrock. I'm finishing an MS in Computer Science at Georgia Tech and M.eng in Automation and Smart Systems at McMaster University(April 2027) and looking for new-grad software engineer/AI engineer roles in Canada and the US.

The problems I like most are about correctness under failure: retries that can't charge twice, caches that stay consistent, and LLM output that is checked in code before anyone relies on it.

## Selected projects

- **[Shortloop](https://github.com/Yanyi-He/shortloop)** · Go, CloudWeGo Kitex/Hertz, MySQL, Redis, Kafka, FFmpeg, Kubernetes\
  Short-video backend with fenced transcoding leases, transactional outboxes and idempotent engagement writes. Redis counters converge to MySQL counts through reconciliation. Integration tests exercise concurrent uploads, stale workers, retries and counter drift; CI also runs the full pipeline on Compose and kind. [Design and tradeoffs](https://github.com/Yanyi-He/shortloop/blob/main/docs/ARCHITECTURE.md) · [Measured results and limits](https://github.com/Yanyi-He/shortloop/blob/main/docs/BENCHMARKS.md).

- **[COAN](https://github.com/Yanyi-He/coan)** · AI agent, Django REST Framework, Wagtail, Next.js, PostgreSQL, Redis, Celery, BFF\
  Bilingual community platform for newcomers to Canada. A Next.js backend-for-frontend keeps API tokens server-side; conditional database updates and unique constraints protect event capacity, orders and points. The assistant combines retrieval with contextual-bandit strategy selection and offline policy evaluation. [Design](https://github.com/Yanyi-He/coan/blob/main/docs/DESIGN.md) · [Decision records](https://github.com/Yanyi-He/coan/tree/main/docs/adr).

- **[EngineerRadar](https://github.com/Yanyi-He/engineer-radar)** · AI agent, Python, uv, pytest, GitHub Actions\
  Daily news pipeline with source-reference, quoted-span and numeric checks before publishing a generated claim. These checks verify provenance and numeric presence; semantic support still needs evaluation. It degrades to a rule-ranked digest when model access or budget is unavailable, and preserves user edits in generated Obsidian notes. [Architecture](https://github.com/Yanyi-He/engineer-radar/blob/main/docs/ARCHITECTURE.md).

- **[BeaverKV](https://github.com/Yanyi-He/beaverkv)** · Go, Raft, WAL, TLS/mTLS\
  Fixed-membership coordination store with a hand-written consensus core, fsynced WAL, snapshots and retry identities preserved across restarts. Real-process tests exercise leader loss, minority reads, full restart and backup restoration. Logged reads favor a small, auditable implementation over read throughput. [Architecture](https://github.com/Yanyi-He/beaverkv/blob/main/docs/ARCHITECTURE.md) · [Production readiness gates](https://github.com/Yanyi-He/beaverkv/blob/main/docs/PRODUCTION.md).

- **[StudyBuddy](https://github.com/Yanyi-He/studybuddy)** · AI agent, MCP, Python, SQLite FTS5\
  Local-first learning ledger. Indexes an Obsidian vault without writing to it, records versioned assessment evidence and append-only corrections, and restores state from a validated JSONL log. The docs distinguish fixed-item results from general mastery. [Architecture and limits](https://github.com/Yanyi-He/studybuddy/blob/main/docs/ARCHITECTURE.md).

Also: **[ai-engineer-roadmap](https://github.com/Yanyi-He/ai-engineer-roadmap)** — an AI Engineer learning route built from 367 job descriptions and official vacancy data, with generated bilingual docs and CI validation.

## Open source

- **[Uber Kraken #768](https://github.com/uber/kraken/pull/768)** (merged): replaced the local `errutil` helper with Go's standard `errors.Join`.

## Work I can't share

At **BMO**, I work on **Lexi**(A banker-facing agentic chatbot) and other internal AI and AWS services. The source code is private; these are the areas I contribute to:

- **Agent execution and evaluation:** Python/FastAPI and LangGraph, asynchronous SQS-triggered Lambda workers, RDS PostgreSQL checkpoints, LangSmith tracing and RAGAS evaluation.
- **Agentic RAG routing:** combining deterministic document lookup with model-based routing, with regression tests to check routing behavior and unnecessary Amazon Bedrock calls.
- **AWS backend engineering:** TypeScript/Node.js APIs, OAuth and mTLS integration, DynamoDB caching, and production investigations with CloudWatch and Dynatrace. In a separate internal analytics service, I separated FastAPI serving from S3/EventBridge-triggered ECS data builds and worked on snapshot rebuilding and concurrent build deduplication.

I can discuss the failure modes, design choices and evaluation approach using non-confidential examples.

## Tools I use day to day

TypeScript/JavaScript · Python · Go · Java · C/C++ · Ruby · SQL\
Node.js · FastAPI · Django · PostgreSQL · Redis · Docker\
AWS: Lambda, API Gateway, SQS, DynamoDB, ECS, CDK\
LangGraph · Bedrock · RAG evaluation (RAGAS, LangSmith)\
Codex, Claude Code, Copilot

## Contact

[LinkedIn](https://www.linkedin.com/in/yanyi-he-76b730328) · yanyihegt@gmail.com
