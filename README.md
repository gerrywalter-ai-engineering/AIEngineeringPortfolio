# Gerry Walter

<p align="center">
  <strong>Senior Full Stack &amp; Applied AI Engineer</strong><br>
  Java · Spring Boot · Python · TypeScript · LLM, RAG, LangGraph, MCP · Local inference
</p>

<p align="center">
  <a href="mailto:gerrywalter@hotmail.de">Email</a> |
  <a href="https://www.linkedin.com/in/pickup-a-full-developer">LinkedIn</a> |
  <a href="https://github.com/gerrywalter-ai-engineering">GitHub</a> |
  <a href="PORTFOLIO.md">Portfolio overview</a> |
  <a href="docs/career-timeline.md">Timeline</a>
</p>

<p align="center">
  <img alt="Applied AI" src="https://img.shields.io/badge/Applied%20AI-RAG%20%7C%20Agents%20%7C%20Evaluation-1f6feb">
  <img alt="Engineering" src="https://img.shields.io/badge/Engineering-Java%20%7C%20TypeScript%20%7C%20Python%20%7C%20C%2B%2B-0969da">
  <img alt="Delivery" src="https://img.shields.io/badge/Delivery-CI%2FCD%20%7C%20QA%20%7C%20Production-2da44e">
</p>

## Summary

Software engineer with 10+ years in enterprise systems (Java, Spring Boot, Angular / React) and 3+ years building production LLM and agent systems in Python and TypeScript. Since October 2025 I work as a **freelance Senior Applied AI Engineer**; before that I was a Senior Full Stack / AI Engineer at DBot Software on the Alpega transport platform, at Hays and at Deutsche Telekom.

My focus is the engineering around the model call: retrieval that finds the right evidence, orchestration that survives failures, outputs that are validated before anyone sees them, and measurements that come with their conditions.

## Case studies

| Case study | Engagement | Period | What it shows |
| --- | --- | --- | --- |
| [DBot Software / Alpega](docs/case-studies/dbot-alpega.md) | Employee, DBot Software | Apr 2023 – Oct 2025 | Hybrid search + RAG across 20,000+ service locations; **>8% lower transport time and operating cost** (internally measured) |
| [SonicMind Connect](docs/case-studies/sonicmind-connect.md) | Freelance | Oct 2025 – Aug 2026 | Eight-agent pipeline, LangGraph with Postgres checkpoints, human approval, isolated failures |
| [Lizard-LLM](docs/case-studies/lizard-llm.md) | Freelance | Jun – Aug 2026 | Native C++ / Direct3D 12 inference; **+23.6% batch throughput vs. llama.cpp**, conditions attached |
| [JBWhisper Community & Pro](docs/case-studies/jbwhisper.md) | Freelance | Aug 2026 – present | Real-time Rust audio pipeline, LLM decision loop, local hybrid retrieval, live avatar on Kaggle GPUs |
| [Hays / Matchbox](docs/case-studies/hays-matchbox.md) | Employee, Hays AG | Mar 2022 – Apr 2023 | Angular + Java / Spring Boot recruiting platform across three connected systems |
| [Deutsche Telekom](docs/case-studies/deutsche-telekom.md) | Employee, Deutsche Telekom | May 2017 – Oct 2019 | Broadband provisioning (FlexProd) and first-level diagnostics (SKS-ES) |

## Open-source projects

TicketPilot and Belegprüfer are my own projects, published as open source only.

| Repository | What it is |
| --- | --- |
| [ticketpilot-ai-support-agent](https://github.com/gerrywalter-ai-engineering/ticketpilot-ai-support-agent) | AI customer-support agent that resolves tickets end to end (refunds, plan changes, invoices) under a deterministic policy engine: 10/10 attacks blocked, 0 unsafe actions, eval gate in CI |
| [belegpruefer-invoice-audit-agent](https://github.com/gerrywalter-ai-engineering/belegpruefer-invoice-audit-agent) | AI document agent that audits invoices and contracts with proof for every field (page + quote), deterministic VAT, total, IBAN and duplicate checks, contract risk flags. Held-out F1 0.93 / 0.98, evidence precision 0.999, $0.0006 per document; runs offline with local models |
| [lizard-llm-community](https://github.com/gerrywalter-ai-engineering/lizard-llm-community) | Open-source edition of the local inference runtime (Apache-2.0) |
| [jbwhisper-community](https://github.com/gerrywalter-ai-engineering/jbwhisper-community) | Open-source edition of the interview-practice app (Apache-2.0) |

## How I work

- **Guardrails in code, not in prompts.** Permissions, limits and side effects are decided by deterministic code; the model proposes, the system checks.
- **State you can recover.** Long-running agent work is checkpointed, side effects are idempotent, and one failed integration does not fail the run.
- **Numbers with their conditions.** Every benchmark states hardware, model, batch size and sample count, including the results that did not improve.
- **Same delivery discipline as any other service.** Tests, CI gates, ADRs, controlled releases.

## Core technologies

| Category | Technologies |
| --- | --- |
| Applied AI | RAG, hybrid search (BM25 / FTS5 + embeddings, RRF), pgvector, structured outputs (JSON Schema), evaluation, model routing, cost control |
| Agents | LangGraph, LangChain, MCP (server and client), tool calling, human in the loop, durable checkpoints |
| Backend | Java 8–21, Spring Boot, Java EE, JPA / Hibernate, REST, Kafka, Node.js, Python, FastAPI, Rust (Tokio) |
| Frontend | TypeScript, React, Angular, Tauri 2 |
| Data and operations | PostgreSQL, Oracle, Supabase, Redis / BullMQ, SQLite, Docker, Kubernetes / OpenShift, Jenkins, GitHub Actions, Prometheus, Azure, GCP |
| Native and runtime | C++17, Direct3D 12, HLSL, GGUF, quantization, KV cache, speculative decoding, WASAPI audio |

## CVs

| Version | English | German |
| --- | --- | --- |
| Applied AI | [Applied AI CV](documents/cv/Gerry_Walter_Applied_AI_EN_CV.pdf) | [Applied AI Lebenslauf](documents/cv/Gerry_Walter_Applied_AI_DE_CV.pdf) |
| Full Stack | [Full Stack CV](documents/cv/Gerry_Walter_Full_Stack_EN_CV.pdf) | [Full Stack Lebenslauf](documents/cv/Gerry_Walter_Full_Stack_DE_CV.pdf) |
| Java / Backend | – | [Java / Backend Lebenslauf](documents/cv/Gerry_Walter_Java_Backend_DE_CV.pdf) |

## Contact

- Email: [gerrywalter@hotmail.de](mailto:gerrywalter@hotmail.de)
- LinkedIn: [linkedin.com/in/pickup-a-full-developer](https://www.linkedin.com/in/pickup-a-full-developer)
- GitHub: [github.com/gerrywalter-ai-engineering](https://github.com/gerrywalter-ai-engineering)
- Available for permanent roles, contracts and freelance projects: remote, hybrid or on-site in Germany
