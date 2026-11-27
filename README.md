# Yanyi He

I build backend and AI systems. I'm a Software Engineer Co-op at BMO, working on TypeScript/Node.js APIs on AWS and LLM agent services with LangGraph and Amazon Bedrock. I'm finishing an MS in Computer Science at Georgia Tech (April 2027) and looking for new-grad software engineering roles in Canada and the US.

The problems I like most are about correctness under failure: retries that can't charge twice, caches that stay consistent, and LLM output that is checked in code before anyone relies on it.

## Projects

<!-- v2 (after the ledgerline MVP, ~Jan 2027): put ledgerline first.
- **[ledgerline](https://github.com/Yanyi-He/ledgerline)** · TypeScript, PostgreSQL, AWS CDK, SQS\
  Stripe-style payments API with idempotency keys, a double-entry ledger, a transactional outbox, signed webhooks and daily reconciliation. Chaos tests replay [N] retried and faulted requests with zero duplicate charges and zero unbalanced transactions; [X] RPS at p99 [Y] ms in k6.
-->

<!-- Step 1: uncomment once engineer-radar is public.
- **[EngineerRadar](https://github.com/Yanyi-He/engineer-radar)** · Python, uv, pytest, GitHub Actions\
  Daily news pipeline for AI and backend engineers. A tiered LLM pipeline triages 25 sources; every claim the writer model produces must quote its source, and the quote and every number are verified in code before the note is written. With no API key or budget it falls back to a rule-ranked digest.
-->

- **[ai-engineer-roadmap](https://github.com/Yanyi-He/ai-engineer-roadmap)** · Python, generated docs, CI\
  An AI Engineer learning route built from 367 job descriptions and official vacancy data: 127 units, 17 labs, 4 capstones and 381 interview self-checks. Pages and charts are generated from JSON data and checked by a CI validator.

<!-- Step 1: uncomment once studybuddy is public.
- **[StudyBuddy](https://github.com/Yanyi-He/studybuddy)** · Python, SQLite FTS5\
  Local-first learning ledger. Indexes an Obsidian vault without writing to it, records learning evidence as append-only events, and rebuilds state from a JSONL log.
-->

- **[resume-agent-backend](https://github.com/Yanyi-He/resume-agent-backend)** · Python, FastAPI, LangGraph, PostgreSQL, Docker\
  Résumé optimizer API. A multi-agent LangGraph workflow tailors a résumé to a job description, scores ATS, hiring-manager and truthfulness risks, and writes PDF and DOCX output. Deterministic mock agents let the whole pipeline run offline without API keys.

<!-- Uncomment if COAN agrees to open-source the platform.
- **[COAN](https://github.com/Yanyi-He/coan)** · Django REST Framework, Wagtail, Next.js, PostgreSQL, Redis, Celery\
  Bilingual community platform for newcomers to Canada. Next.js backend-for-frontend keeps tokens server-side, registration APIs stay correct under concurrent retries, and the assistant uses hybrid retrieval with off-policy evaluation.
-->

## Work I can't link

My co-op and internship code is private. On my résumé: an asynchronous GenAI backend (FastAPI, LangGraph, SQS-triggered Lambda workers, PostgreSQL checkpoints), a partner-access API on Lambda and API Gateway with role-based access, and a production root-cause analysis across 73K+ API calls.

## Tools I use day to day

TypeScript · Python · SQL\
Node.js · FastAPI · Django · PostgreSQL · Redis · Docker\
AWS: Lambda, API Gateway, SQS, DynamoDB, ECS, CDK\
LangGraph · Bedrock · RAG evaluation (RAGAS, LangSmith)

## Contact

[LinkedIn](https://www.linkedin.com/in/yanyi-he-76b730328) · yanyihegt@gmail.com
