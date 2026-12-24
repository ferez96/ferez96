![Profile Views](https://komarev.com/ghpvc/?username=ferez96&color=grey&style=flat)

# Dương Thái Minh (Ferez)

![Go](https://img.shields.io/badge/Go-00ADD8?style=flat&logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-ferez96-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/ferez96)

Senior Backend & Distributed Systems Engineer in Ho Chi Minh City. 7+ years of backend work, mostly in Go and Python.
Now combining that experience, engineering foundations and AI tools to create real value.

Open to new roles: remote, or in Ho Chi Minh City. Open to relocation.

[ferez96.com](https://ferez96.com)

## Experience

**GHN (Giao Hàng Nhanh)** · Senior Staff Engineer (Go) · Jul 2026 – Oct 2026

Payroll and compensation systems, HR & Workforce team.

- **Commission policy simulator, sole engineer from design through testing.** Built to show the payroll effect of a policy change before it runs, instead of working it out in Excel. Go, PostgreSQL, gRPC, OpenTelemetry, React and TypeScript.
- **Deterministic mode, designed in from the start.** The calculation runs without an LLM and is built never to return a silently wrong number.

**Axon** · Software Engineer II (Go) · Mar 2022 – Dec 2025

Backend services for evidence markers, AI video redaction and video rendering, across 10 production environments, on a platform serving 18,000+ law enforcement agencies. Kubernetes, Azure SQL, Cassandra, Redis, Kafka, ActiveMQ, Terraform, ArgoCD.

- **Marker Management Service, owner.** Led its extraction from the monolith. Found that one screen hid two separate domains, and consolidated only the one where five services wrote to the same data. Migrated with zero downtime. Teams no longer had to coordinate releases to change it.
- **Face Re-Identification, design co-lead.** Identity clustering across up to 12 hours of video evidence. Defended the design in formal design review. Part of Axon's Top 5 Giant Leaps 2024.
- **Video render workers, latency incident.** Worked with a senior engineer on CPU starvation among 140 pods. After the requests and limits were re-tuned, the CPU floor per pod under contention went from about 4.5 to 10 cores.

**Teko** · Backend Engineer (Go, Python) · Sep 2019 – Jan 2022

Invoice calculation for millions of orders, financial transaction processing and finance document management.

**VNG (Zalo)** · Intern to Associate Software Developer (Java, C++) · Jan 2018 – May 2019

Internal JVM profiling library for APM and dashboard visualization.

## AI products I built for myself

- **Agent harness** (Claude Code, Python, Go, private): review agents, guardrails enforced by code, health checks that catch silent failures and a Telegram bridge.
- **jarvis-agent** (Python, Chroma, MCP, private): retrieval over my own notes in Vietnamese and English. Indexing runs locally and access is read-only.
- **repo-inspector** (Python, private): a code knowledge base where every claim cites its evidence in the source.
- **[career-path](https://github.com/ferez96/career-path-2026)** (Claude plugin): five skills for running a software engineering job search from your own notes.

## Other projects

- **[Progames](https://github.com/ferez96/progames)** (Go): players submit bots that compete at Caro (Gomoku). The system compiles and runs them in containers with no network access, then replays each match. Architecture decisions, CI and security checks are in the repo.
- **[Road2BlackRed](https://github.com/ferez96/road2blackred)** (C++, Go, Python): my competitive programming archive since 2017.

## Skills

| | |
|---|---|
| **Languages** | Go, Python, Java, C++ |
| **Architecture** | Distributed systems, microservices, event-driven architecture, API design, domain modeling |
| **AI** | AI automation, agent systems, Claude Code (subagents, skills, hooks), MCP servers, semantic search |
| **Data and messaging** | PostgreSQL, Azure SQL, MySQL, Cassandra, Redis, Kafka, RabbitMQ, ActiveMQ |
| **Infrastructure** | Kubernetes, Docker, Terraform, ArgoCD |
| **Observability** | Prometheus, Grafana, OpenTelemetry, Splunk, Sentry |

## Competitive programming

- Vietnam Informatics Olympiad 2017, First Prize
- ACM-ICPC 2016, Vietnam National rank 19, Asia Nha Trang Regional rank 38
- Founder, Bach Khoa Algorithms Club (2019 – 2020)

## Activity

![Contribution Graph](https://github-readme-activity-graph.vercel.app/graph?username=ferez96&theme=github-compact&hide_border=true)
