# DBot Software / Alpega

## Hybrid search and RAG for transport operations

| | |
| --- | --- |
| Engagement | Senior Full Stack / AI Engineer, DBot Software, embedded in the Alpega engagement |
| Period | Apr 2023 – Oct 2025 (remote) |
| Client platform | Alpega TMS, a transport-management platform (public figures: 80,000 carriers, 200,000 users, 80 countries; microservices on Azure Red Hat OpenShift) |
| Team | DBot engagement of 15+ developers |
| Stack | Java, Spring Boot, REST, Kafka, PostgreSQL, hybrid search, RAG, Docker, Jenkins CI/CD |

## The problem

Drivers, consultants and transport teams had to choose a cleaning or service station among more than 20,000 locations worldwide. The right choice depends on where the vehicle is, what it carried, what it will load next, opening times, station capabilities and cleaning standards (EFTCO, EFTCI, ENFIT context). Without ranked guidance, that decision was made by hand, with phone calls and experience.

## My contribution

- Built Java / Spring Boot services and REST integrations behind the **discovery, guidance and booking** workflows used by drivers, consultants and transport teams.
- Designed a **four-stage hybrid-search and RAG workflow** that ranks stations by carrier position, shipment state, operational history and station capabilities, and turns transport context into ranked recommendations for loading, unloading, reloading and cleaning.
- Covered the services with automated API, integration and regression tests in Jenkins CI/CD; wrote documentation and supported controlled releases and production stabilization.

## How the workflow works

```text
carrier position ─┐
shipment state ───┤
history ──────────┼─► hybrid search + RAG (4 stages) ─► ranked recommendations ─► guidance and booking workflow
station data ─────┘
```

Recommendations are ranked by location, time, availability and process fit, and feed into the existing guidance and booking workflows.

## Result

**More than 8% lower transport time and operating cost** for the supported workflow, measured internally. This is a workflow-level result, not a claim about every Alpega customer or the whole platform.

## What this engagement shows

Applied AI inside an enterprise product: start from the operational decision, retrieve only the context that decision needs, keep the rules that must be exact in code, and ship it through the same testing and release discipline as every other service.

## Sources

- [DBot / Alpega engineering portfolio (PDF)](../../documents/portfolio-pdfs/dbot-alpega-engineering-portfolio.pdf)
- [DBot / Alpega source Markdown](../../documents/source-markdown/dbot-alpega-engineering-portfolio.md)
- Public context: Microsoft customer story on Alpega; DBot Software case study "Alpega Group"
