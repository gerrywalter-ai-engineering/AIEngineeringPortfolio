# Portfolio overview

## Positioning

Senior Full Stack and Applied AI Engineer. Ten years of enterprise software for transport, recruiting and telecommunications, and since 2023 production LLM and agent work: first inside the Alpega transport platform at DBot Software, since October 2025 as a freelancer on agent platforms, local inference and real-time desktop AI.

I do not treat AI as a prompt layer. I design the system around it: evidence intake, retrieval, routing, state, permissions, tests, telemetry, failure handling, and the workflow that makes the output usable.

## Engagements

### Freelance, Oct 2025 – present

| Project | My role | Highlights |
| --- | --- | --- |
| [SonicMind Connect](docs/case-studies/sonicmind-connect.md): multi-agent meeting and reporting platform | Architecture and implementation | Eight agents, schema-validated reports, LangGraph with Postgres checkpoints, approval gates, isolated parallel actions, row-level-security tenancy |
| [Lizard-LLM](docs/case-studies/lizard-llm.md): local LLM inference for Windows | Inference engine and serving layer | C++ / Direct3D 12 kernels, GGUF, KV and prefix cache, speculative decoding; +23.6% batch throughput vs. llama.cpp; OpenAI- and Ollama-compatible API |
| [JBWhisper](docs/case-studies/jbwhisper.md): real-time interview-practice copilot, Community and Pro editions | Desktop app, audio pipeline, retrieval, avatar worker | Rust / Tauri 2, WASAPI + Silero VAD, LLM decision loop, FTS5 + vector retrieval, live avatar on Kaggle GPUs, edition limits enforced in Rust |

### Employment

| Employer | Role | Highlights |
| --- | --- | --- |
| [DBot Software / Alpega](docs/case-studies/dbot-alpega.md), Apr 2023 – Oct 2025 | Senior Full Stack / AI Engineer | Java / Spring Boot services, discovery and booking workflows, four-stage hybrid-search and RAG workflow; >8% lower transport time and operating cost (internally measured) |
| [Hays AG](docs/case-studies/hays-matchbox.md), Mar 2022 – Apr 2023 | Senior Full Stack Developer | Matchbox Neo: Angular + Java / Spring Boot; integrations with Matchbox Legacy and 3 Story Software |
| [Deutsche Telekom](docs/case-studies/deutsche-telekom.md), May 2017 – Oct 2019 | Full Stack Engineer | Java EE / Spring for FlexProd (broadband provisioning) and SKS-ES (first-level diagnostics) |
| KWW Water Group, Nov 2015 – Mar 2017 | Java Developer | Java EE and Spring MVC modules for ERP and CRM processes |
| ENP Group, Feb 2012 – Sep 2017 | Frontend Developer, contract | CRM and CMS modernisation; contract work alongside later full-time roles |

## Engineering profile

**Applied AI and agents.** RAG and hybrid search, structured outputs, multi-agent workflows with explicit state and checkpoints, human approval, partial-failure isolation, evaluation with CI gates, LLM gateways with fallback chains.

**Enterprise foundation.** Java 8–21, Spring Boot, Java EE, JPA / Hibernate, REST, Kafka; Angular and React frontends; automated testing, CI/CD, production stabilisation.

**Systems and runtime.** Native C++ inference on Direct3D 12, GGUF and quantisation, Rust audio pipelines on Windows, latency measured end to end.

## How to review this repository

Start with the [README](README.md) for fit, open the case study closest to the role, and use the [timeline](docs/career-timeline.md) for dates. Public code is linked from the README; the documents under `documents/` hold the CVs and the original portfolio material for the employed roles.
