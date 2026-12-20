# 🚀 Study and Career Roadmap to Become a Forward Deployed Engineer

> **License:** [Zero Public License](./LICENSE) · **Contributions:** [CONTRIBUTING.md](./CONTRIBUTING.md) · **Templates:** [Discovery Brief](./templates/discovery-brief.md) · [Design Doc](./templates/design-doc.md) · [Runbook & RCA](./templates/runbook-and-postmortem.md) · [Readiness Tracker](./templates/readiness-tracker.md)

A practical, end-to-end study guide, portfolio blueprint, and interview playbook for becoming a **Forward Deployed Engineer (FDE)** across software, data, and AI-focused roles.

## Table of Contents

- [Executive summary](#-executive-summary)
- [Choose your track](#-choose-your-track)
- [What Forward Deployed Engineers do](#-what-forward-deployed-engineers-do)
- [Skills that hiring teams expect](#-skills-that-hiring-teams-expect)
- [Hiring process and interviews](#-hiring-process-and-interviews)
- [Learning path and roadmaps](#-learning-path-and-roadmaps)
- [Portfolio, capstone, and templates](#-portfolio-capstone-and-templates)
- [Career strategy, compensation, and progression](#-career-strategy-compensation-and-progression)

## ✅ Executive summary

Forward Deployed Engineers build and ship production systems directly with customers. You embed with a customer team, translate messy business workflows into working software, and drive adoption in real environments. Major AI and enterprise vendors now describe the role as end-to-end delivery—from discovery and technical scoping to system design, implementation, and production rollout.

The role varies by company and industry. Some FDE roles are software-heavy and resemble full-stack delivery plus platform extension. Others are AI-heavy and focus on LLM-powered applications, evaluation, and deployment patterns. Some are field-heavy and focus on hardware, networking, operations, and training in high-stakes environments.

A practical way to prepare is to build one strong delivery loop and repeat it: pick a realistic customer problem, implement an MVP, harden it, deploy it, measure adoption, and write the playbook. This matches how most FDE job descriptions define success, including repeatable patterns and field feedback into product roadmaps.

## 🎯 Choose your track

Use this quick-start guide to jump straight to the timeline and focus areas that match your background (assuming 10 to 12 focused hours per week):

| Starting profile | Recommended timeline | Focus first | Jump to |
|---|---|---|---|
| **Beginner** (no prior SWE experience) | 12–24 months | Programming foundations, Git, SQL, then full-stack MVP + cloud deploy | [12-Month](#12-month-roadmap-monthly-milestones) or [24-Month Roadmap](#24-month-roadmap-monthly-milestones) |
| **Mid-level SWE** (1–3 years experience) | 4–6 months | System design, IaC/cloud hardening, customer-style capstone, discovery mocks | [6-Month Roadmap](#6-month-roadmap-weekly-milestones) & [Capstone](#suggested-capstone-project) |
| **Senior / Tech Lead** | 2–3 months | Outcome-driven narrative, AI/data capstone module, playbooks, stakeholder story bank | [Templates](#actionable-fde-templates), [Interview Prep](#mock-interview-question-examples-and-study-strategies) & [Career Strategy](#-career-strategy-compensation-and-progression) |

**Target specialization notes:** This roadmap targets software, data, and AI deployment FDE roles rather than hardware/defense field roles requiring specialized physical logistics or security clearances. If you are targeting **AI-FDE** roles, prioritize the LLM, MCP, evaluation, and observability modules; for **Data-FDE** roles, prioritize Spark, Delta Lake, and Airflow.

## 🧭 What Forward Deployed Engineers do

Most companies converge on the same core loop: **embed, build, deploy, drive adoption, and feed learnings back into the product**.

### Common responsibilities across software and AI-focused FDE roles
- **Discovery and scoping:** Map workflows, constraints, stakeholders, and success metrics.
- **Architecture and implementation:** Build full-stack systems, integrations, and data flows, often on the company’s platform or APIs.
- **Production rollout and operations:** Ship to production, monitor, troubleshoot incidents, and run root cause analysis (RCA) when needed.
- **Codifying repeatable patterns:** Turn one-off delivery into reusable building blocks, playbooks, and product feedback.

The role can look like consulting from the outside, but several companies explicitly emphasize software engineering depth and building real systems, not slideware. For example, Palantir’s own description contrasts customer-embedded configuration and rapid delivery on top of existing platforms with traditional consulting.

Company and industry variation matters. Travel and on-site expectations differ widely, from moderate travel in many software roles to very high travel in field deployment roles.

### How the role varies by company

| Company | What you deploy | What you build most weeks | Customer environment signals | Travel and embedding signal |
|---|---|---|---|---|
| **Palantir Technologies** | Data-driven decision platforms and customer-specific workflows | Data integration, applications, platform configuration, production hardening, stakeholder engagement | "Wrangling massive scale data", "developing custom applications", direct engagement from technical teams to executives | Travel up to ~25% noted in one FDSE posting |
| **Databricks** | Full-stack applications on a data and AI platform | Architecture plus delivery spanning data engineering, AI, and application development | "Embed directly", "own architecture", "secure and scalable", cross-functional with sales and product | Embedding is explicit in the role definition |
| **OpenAI** | Frontier model deployments and customer full-stack systems | Discovery, scoping, system design, build, production rollout, playbooks, and code contribution | Success measured by production adoption, workflow impact, and eval-driven feedback | Travel up to 50% appears in multiple postings |
| **Anthropic** | Production applications built with Claude models | Build production apps inside customer systems, deliver technical artifacts, codify deployment patterns | Explicit focus on enterprise deployment, customer workflows, safety and reliability expectations | Travel 25% to 50% stated |
| **Salesforce** | Agentic workflows and enterprise integrations in the Salesforce ecosystem | Agent design, orchestration, integrations, performance constraints, CI/CD, incident support | Heavy emphasis on enterprise integration patterns, governance, and client workshops | Posting focuses on enterprise customers and delivery; travel not central in that India role |
| **Scale AI** | Customer-specific data infrastructure for advanced AI | Full-stack features and infrastructure, rapid experimentation, daily interaction with technical customers | Explicit exposure to AI labs and government agencies plus end-to-end development | Embedding and daily customer collaboration are explicit |
| **Anduril Industries** | Deployed defense systems in the field | Deployment operations, troubleshooting across hardware, software, and networking, training, RCAs | Strong operations and logistics flavor, unpredictable field problems | Travel up to 80% stated in one air defense FDE role |
| **C3.ai** | Enterprise AI applications and customer projects | Customer-related projects across industries, problem understanding, application context | Career messaging highlights multiple customer projects and real-world applications | Embedding is implied through customer-centric project work |

**Market signal:** AI vendors and large platforms increasingly frame FDE as the mechanism that turns prototypes into production adoption, driving rapid growth in forward-deployed postings across enterprise AI teams.

## 🛠️ Skills that hiring teams expect

A rigorous way to think about FDE readiness is a four-layer stack:
1. **Core software engineering:** Deliver and maintain production code.
2. **Systems and cloud:** Deploy, operate, and secure what you build.
3. **Data and AI:** Move data, integrate models, and measure quality.
4. **Customer delivery:** Run discovery, manage stakeholders, and drive adoption.

### Technical skills (grounded in job descriptions)

#### Languages and application engineering
- Strong coding in at least one general-purpose language, commonly Python plus JavaScript or TypeScript. Palantir lists Python, Java, C++, and TypeScript/JavaScript; OpenAI includes Python and JavaScript or comparable stacks.
- Full-stack delivery capability. Databricks describes building custom full-stack applications and end-to-end systems spanning data engineering, AI, and application development.
- API and integration skills. Salesforce’s Agentforce role lists enterprise integrations with APIs, middleware, and event-driven architectures, plus strong debugging across multi-system issues.

#### Cloud, infrastructure, and operations
- Cloud architecture basics and the ability to reason about tradeoffs. The AWS Well-Architected Framework formalizes best practices across security, reliability, cost, and performance.
- Containers and orchestration (Docker and Kubernetes) for repeatable environments and enterprise runtimes.
- Infrastructure as Code (Terraform) to build, change, and version infrastructure safely and repeatably.
- Incident response and production debugging: OpenAI emphasizes prototype-to-stable-production, Salesforce emphasizes incident troubleshooting and RCA, and Palantir highlights handling field outages and root cause work.

#### Data engineering and data systems
- Large-scale data wrangling and relational modeling (PostgreSQL/SQL).
- Distributed data processing (Apache Spark) with APIs in Python, Java, and Scala.
- Lakehouse storage frameworks (Delta Lake) for ACID transactions and unified batch/streaming.
- Workflow orchestration (Apache Airflow) for scheduled, observable, recoverable pipelines.

#### Security and governance
- Web and application security literacy grounded in the OWASP Top 10.
- Cloud security, least-privilege IAM, and secrets management for regulated enterprise environments.
- Agent and LLM security: guardrails, prompt-injection defenses, tool allowlists, and data exposure controls.

#### GenAI and LLM deployment skills (for AI-focused FDE roles)
- Core patterns: RAG, multi-agent systems, structured outputs, tool calling, Model Context Protocol (MCP), fine-tuning, and production optimization.
- Evaluation and observability: offline/online eval harnesses (e.g., Promptfoo, MLflow), tracing and telemetry (OpenTelemetry, Langfuse), and failure taxonomies.
- Frameworks frequently cited in postings: Hugging Face Transformers, LangChain, DSPy, and vendor SDKs.

### Soft skills (grounded in job descriptions)

- **Client-facing execution:** Stakeholder management from technical teams to executives (Palantir), acting as a "trusted technical advisor" (Databricks), and running discovery workshops (Salesforce).
- **Communication and teaching:** Being both a teacher and a student while guiding users through troubleshooting (Anduril) and teaching technical concepts to varied audiences (Databricks).
- **Product sense and outcomes focus:** Measuring success by production adoption and measurable workflow impact, not by shipping code alone (OpenAI).

### Skill priorities by FDE role type

| Skill area | Core for most FDE roles | AI model deployment FDE | Data platform FDE | Enterprise workflow FDE | Field deployment FDE |
|---|---|---|---|---|---|
| Production code quality, tests, debugging | High | High | High | High | Medium, plus physical ops |
| System design under constraints | High | High (eval-driven tradeoffs) | High (scalability & security) | High (platform limits & integrations) | Medium (field reliability & availability) |
| Cloud and infra | High | High | High | Medium to high | High (networking & hardware) |
| Data engineering | Medium to high | Medium (depends on customer workflows) | High | Medium (integration & governance) | Low to medium |
| LLM apps, MCP, evals, LLMOps | Increasingly important | Very high | Medium to high | Medium (agentic workflows) | Low |
| Customer discovery, workshops, executive comms | High | High | High | High | High (plus training & field support) |

## 📋 Hiring process and interviews

Most FDE hiring follows a standard software engineering structure, then adds role-specific delivery assessments.

A representative modern process (documented by OpenAI):
1. Application and resume review.
2. Introductory calls with recruiter or hiring manager.
3. Skills-based assessments that vary by team (pair coding, take-home projects, technical tests).
4. Final interviews, often 4 to 6 hours with 4 to 6 interviewers over 1 to 2 days.

Databricks describes engineering interviews as a mix of technical and soft-skills assessments, typically 45 to 90 minutes long, emphasizing realistic environments, code structure, debugging, and learning new domains. Full-stack loops often test web fundamentals (HTTP, WebSockets, authentication, browser fundamentals, API and data modeling).

### FDE-specific interview formats

- **Coding and debugging (practical):** Write working, well-tested code—often progressively extending a small program from a feature spec.
- **Systems and solution design:** Design architectures under real customer constraints, focusing on scoping, phased rollouts, and tradeoffs between speed, scope, and reliability.
- **Customer scenario and case study:** Run mock discovery and decompose a messy business problem into an MVP plan with measurable outcomes.
- **Behavioral and collaboration:** Demonstrate ownership, clarity, judgment, and stakeholder communication under ambiguity.

### Practical interview formats and preparation

| Interview format | What it tests | Example prompt style | Preparation strategy |
|---|---|---|---|
| **Pair coding + tests** | Correctness, code quality, debugging, test habits | Implement a service endpoint plus tests, then extend it | Practice building small features end-to-end with a fast edit-compile-debug loop and test harness |
| **Full-stack build** | Web fundamentals, API contracts, data modeling | Add auth, caching, pagination, background jobs | Build one capstone with real API + UI + DB, then measure performance and failure handling |
| **System design** | Tradeoffs, scalability, security, rollout plan | Design a customer deployment architecture and rollout phases | Use AWS Well-Architected pillars to structure tradeoffs; write one-page design docs and iterate |
| **Decomposition & discovery** | Clarity, requirements, stakeholder mapping, MVP planning | Map a messy business workflow into a scoped deliverable | Run mock discovery; write problem statements, constraints, and success metrics before solutioning |
| **AI deployment case** *(AI FDE)* | RAG, agents, evals, failure modes, safety constraints | Build an agent workflow, define evals, harden and deploy | Practice evaluation and iteration loops; include guardrails, tracing, and monitoring |

## 🗺️ Learning path and roadmaps

This learning path prioritizes the minimum set of skills needed to ship and operate a customer-embedded system. It forces integration work early because integration and ambiguity are recurring themes across FDE roles.

### Prioritized topic order

1. **Phase 1 — Core engineering foundation:** Programming fundamentals, Git, CLI, debugging habits, practical data structures and algorithms, SQL and relational modeling.
2. **Phase 2 — Product delivery foundation:** Backend APIs (auth, validation, tests), frontend UI consuming your APIs, documentation, runbooks, and stakeholder-style updates.
3. **Phase 3 — Deployment and operations:** Containers, CI/CD, observability, cloud deployment basics, IaC, security baselines, and threat modeling.
4. **Phase 4 — Data and AI delivery:** Data pipelines and orchestration, distributed processing basics, LLM application patterns, MCP/tool use, evaluation, and reliability.

### Vetted resources mapped to the roadmap

| Skill goal | Primary resource | Why it fits FDE preparation |
|---|---|---|
| Programming foundations | [CS50x (Harvard)](https://pll.harvard.edu/course/cs50-introduction-computer-science) | Designed for beginners and emphasizes correctness, design, and style—mapping directly to production expectations |
| Algorithms and DS | [MIT 6.006 (MIT OpenCourseWare)](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/) | Strong DS and algorithm grounding for coding screens and performance reasoning |
| SQL and relational basics | [PostgreSQL Tutorial](https://www.postgresql.org/docs/current/tutorial.html) | Hands-on intro to relational concepts and SQL used in most customer systems |
| Backend API building | [FastAPI Tutorial](https://fastapi.tiangolo.com/tutorial/) | Step-by-step API development with typed contracts and production-oriented patterns |
| Frontend delivery | [React Quick Start](https://react.dev/learn) | Covers core UI patterns used daily in full-stack delivery roles |
| Type safety for UI & services | [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html) | Practical guide to types and patterns used in production TS stacks |
| Containers | [Docker Get Started](https://www.docker.com/get-started/) | Core skill for repeatable environments and deployment handoffs |
| Kubernetes basics | [Kubernetes Overview](https://kubernetes.io/docs/concepts/overview/) | Common enterprise runtime for deployed services |
| Infrastructure as Code | [Terraform Documentation (HashiCorp)](https://developer.hashicorp.com/terraform/docs) | Enables reproducible environments and clean delivery artifacts |
| Cloud architecture tradeoffs | [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/framework.html) | Structured way to reason about security, reliability, cost, and performance |
| Distributed data processing | [Apache Spark Documentation](https://spark.apache.org/documentation.html) | Common in data platform and enterprise analytics deployments |
| Lakehouse table reliability | [Delta Lake Documentation](https://docs.delta.io/) | Durable storage and unified batch + streaming patterns |
| Workflow orchestration | [Apache Airflow Documentation](https://airflow.apache.org/docs/) | Teaches scheduled, observable, and recoverable data pipelines |
| App security baseline | [OWASP Top 10](https://owasp.org/projects/top-ten) | Standard coverage of top application risks and mitigation thinking |
| LLM building blocks | [Hugging Face Transformers](https://huggingface.co/docs/transformers/en/index) | Practical model usage, fine-tuning, and inference vocabulary |
| Agent frameworks | [LangChain Documentation](https://docs.langchain.com/) | Commonly referenced in modern AI deployment roles |
| Structured LLM programs | [DSPy Documentation](https://dspy.ai/current/) | Matches job descriptions that call out DSPy for programmatic GenAI systems |
| Tool & context integration | [Model Context Protocol (MCP) Docs](https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro) | Standard protocol for connecting LLM agents securely to enterprise tools and data |
| LLM evaluation & testing | [Promptfoo Documentation](https://www.promptfoo.dev/docs/intro/) | Practical CLI/CI framework for regression-testing prompts, RAG, and agent guardrails |
| Observability & tracing | [OpenTelemetry Docs](https://opentelemetry.io/docs/) & [Langfuse Docs](https://langfuse.com/docs) | End-to-end distributed tracing for services and LLM/agent latency, cost, and quality |
| ML lifecycle & tracking | [MLflow Documentation](https://mlflow.org/docs/latest/) | Core vocabulary for tracking, evaluating, packaging, and deploying ML/LLM systems |
| Vendor platform depth *(optional)* | [Databricks Training](https://www.databricks.com/learn/training/home) & [Salesforce Trailhead](https://trailhead.salesforce.com/) | High-leverage if targeting those ecosystems directly |

### Beginner, intermediate, and advanced learning timelines

- **Beginner (no professional programming experience):** 0–3 mo programming + Git + SQL → 3–6 mo full-stack project with tests & basic deploy → 6–12 mo cloud + IaC + productionized capstone → 12–24 mo distributed data, LLM evals, and monitoring.
- **Intermediate (1–3 years as a SWE):** 0–2 mo system design, cloud, and data modeling gaps → 2–4 mo end-to-end customer-style capstone with docs and rollout plan → 4–6 mo weekly discovery/case study mocks and applications.
- **Advanced (senior engineer or tech lead):** 0–1 mo align narrative to customer outcomes and cross-functional delivery → 1–2 mo add AI deployment or data platform capstone module + repeatable playbooks → 2–3 mo mock interviews, story bank, and targeted networking.

### Sample 24-month timeline diagram

```mermaid
gantt
  title Forward Deployed Engineer roadmap timeline
  dateFormat  YYYY-MM-DD
  axisFormat  %b %Y

  section Foundations
  Programming + Git + SQL            :a1, 2027-01-04, 12w
  DS and algorithms for interviews   :a2, 2027-02-01, 16w

  section Delivery skills
  Backend APIs + tests               :b1, 2027-03-01, 12w
  Frontend + full-stack integration  :b2, 2027-04-12, 12w

  section Deployment and operations
  Containers + CI/CD                 :c1, 2027-06-07, 8w
  Cloud + IaC + monitoring           :c2, 2027-07-05, 12w

  section Data and AI
  Data pipelines + orchestration     :d1, 2027-09-27, 12w
  Distributed processing basics      :d2, 2027-11-08, 12w
  LLM apps + MCP + eval + safety     :d3, 2028-01-03, 16w

  section FDE readiness
  Capstone build + playbook          :e1, 2028-04-24, 16w
  Interview prep + applications      :e2, 2028-07-17, 24w
```

### 6-month roadmap (weekly milestones)

A compact plan that still produces a credible portfolio artifact (assumes 10 to 12 hours per week).

<details>
<summary><strong>Expand 24-week milestone table</strong></summary>

| Week | Primary focus | Deliverable by end of week | Assessment metric |
|---|---|---|---|
| 1 | Set up tools, Git, basic Python | Repo created, daily commit habit | 5 days of commits, README with goals |
| 2 | Python basics and debugging | 10 small scripts with tests | 80% of scripts have basic tests |
| 3 | SQL basics with PostgreSQL tutorial | Local Postgres, 20 queries stored in repo | Queries run from a single script |
| 4 | HTTP and APIs, start FastAPI | CRUD API skeleton, OpenAPI docs enabled | All endpoints return typed responses |
| 5 | Data structures needed for coding screens | 15 problems solved, documented patterns | 10 problems solved without hints |
| 6 | Algorithms plus complexity | 15 more problems, time/space notes | Can explain complexity for each |
| 7 | Database modeling | 6-table schema with migrations | Constraints and indexes justified |
| 8 | Backend hardening | Auth, validation, error handling | 90% of endpoints have tests |
| 9 | Containerize the service | Dockerfile + Compose for API and DB | One-command local startup |
| 10 | Basic CI | Lint, tests, build pipeline | CI passes on every PR |
| 11 | React basics | UI reads and writes to your API | Core screens work end-to-end |
| 12 | TypeScript basics | Types for API contracts on UI | Zero `any` types in core pages |
| 13 | Full-stack feature iteration | Add search, pagination, audit log | Feature spec and changelog written |
| 14 | Observability basics | Structured logs, request IDs | Logs support tracing a request end-to-end |
| 15 | Cloud fundamentals | Cloud practitioner-level overview | One-page cloud architecture notes |
| 16 | Deploy first version | Deployed staging environment | Public demo URL and runbook |
| 17 | IaC basics with Terraform | Infrastructure defined in code | Reproducible deploy from scratch |
| 18 | Security baseline | OWASP Top 10 review and threat model for your app | Top 5 risks and mitigations listed |
| 19 | Data pipeline mini-module | Ingest CSV to DB with validation | Data quality checks and metrics |
| 20 | Orchestration mini-module | Scheduled pipeline using Airflow concepts | DAG plus docs and screenshots |
| 21 | AI feature *(optional)* | Simple RAG prototype with eval harness | Offline eval set and baseline score |
| 22 | Production hardening | Rate limits, caching, retries | Load test results documented |
| 23 | Customer-style packaging | One-page design doc + rollout plan | Clear scope, risks, success metrics |
| 24 | Interview prep sprint | 2 mock interviews + refined resume | Feedback incorporated and tracked |

</details>

### 12-month roadmap (monthly milestones)

<details>
<summary><strong>Expand 12-month milestone table</strong></summary>

| Month | Focus | Portfolio output | Readiness metric |
|---|---|---|---|
| 1 | Foundations | CS50x progress plus small scripts | Can implement basic algorithms alone |
| 2 | Algorithms and SQL | 50 DSA problems plus SQL repo | Consistent time-complexity explanations |
| 3 | Backend APIs | Production-style API with tests | Test coverage 80%+ |
| 4 | Frontend | React + TS UI consuming APIs | Core flows usable by a new user |
| 5 | Containers and CI | Docker and CI/CD pipeline | One-command local dev, clean PR flow |
| 6 | Cloud and IaC | Staging deploy with Terraform | Rebuild environment in under 60 minutes |
| 7 | Data pipelines | Airflow-style orchestration and quality | Data checks and backfill strategy |
| 8 | Distributed data basics | Spark basics plus one workload | Can explain partitioning and caching |
| 9 | Security and governance | OWASP plus IAM and secrets handling | Threat model + mitigations implemented |
| 10 | AI delivery *(optional)* | RAG and agent prototype with evals | Repeatable eval results and monitoring plan |
| 11 | Case studies and interviews | 8 mocks plus case write-ups | Clear decomposition and tradeoff thinking |
| 12 | Applications and networking | Targeted outreach plus tailored resume | 20 targeted applications, 10 referrals asked |

</details>

### 24-month roadmap (monthly milestones)

Adds depth matching senior-level expectations: operating under ambiguity, shipping multiple deployments, and codifying playbooks.

<details>
<summary><strong>Expand 24-month milestone table</strong></summary>

| Month | Milestone | Output | Metric |
|---|---|---|---|
| 1 | Programming baseline | CS50x weeks 0 to 2 | Daily practice habit established |
| 2 | Core DS | Arrays, hash maps, sorting | 20 solved problems |
| 3 | SQL fluency | Postgres tutorial chapters 1 to 2 | 30 queries plus schema notes |
| 4 | Backend MVP | CRUD API + tests | CI passing, basic coverage |
| 5 | Backend hardening | Auth, validation, errors | 90% of endpoints tested |
| 6 | UI MVP | React UI integrated | End-to-end demo |
| 7 | Type safety | TS contracts and shared types | Typed API client |
| 8 | Containers | Dockerfile and Compose | One-command developer setup |
| 9 | Cloud basics | AWS foundational architecture | Written architecture doc v1 |
| 10 | IaC | Terraform environment | Reproducible deploy |
| 11 | Observability | Logs, metrics, tracing basics | Runbook created |
| 12 | Security baseline | OWASP review plus fixes | Threat model v1 completed |
| 13 | Data pipeline v1 | Ingest plus quality checks | SLAs defined |
| 14 | Orchestration | Scheduled jobs and backfill | DAG and recovery plan |
| 15 | Distributed processing | Spark job on real dataset | Performance tuning notes |
| 16 | Lakehouse semantics | Delta-style ACID patterns | Upsert and time-travel demo |
| 17 | LLM app design *(optional)* | RAG system design | Clear eval plan |
| 18 | LLM prototype *(optional)* | RAG MVP with retrieval | Baseline eval score |
| 19 | LLM hardening *(optional)* | Guardrails, monitoring, feedback loop | Failure taxonomy documented |
| 20 | Capstone v1 | Full system integrated | Public demo plus docs |
| 21 | Capstone v2 | Multi-tenant, RBAC, audit logs | Security review passed |
| 22 | Case study practice | Weekly discovery and design mocks | 8 mocks completed |
| 23 | Interview loop | Coding, system design, behavioral | Weak areas tracked |
| 24 | Applications | Targeted applications and referrals | Pipeline maintained weekly |

</details>

### Progress rubric and monthly assessment

Track your monthly score using [`templates/readiness-tracker.md`](./templates/readiness-tracker.md).

| Dimension | Beginner (Score 1) | Job-ready (Score 3) | Strong (Score 5) | Evidence artifact |
|---|---|---|---|---|
| **End-to-end delivery** | Can build small scripts | Can ship MVP with docs | Can ship and iterate under constraints | Deployed app + README + runbook |
| **Code quality** | Works sometimes | Tests, lint, clear structure | Strong abstractions and maintainability | CI, coverage report, code review notes |
| **Systems thinking** | Knows components | Can explain tradeoffs | Can design phased rollout and ops | One-page design doc with risks |
| **Data and AI** | Basic SQL | Pipeline with checks | Distributed or LLM system with evals | Data quality dashboard, eval harness |
| **Security** | Knows common risks | Applies OWASP mitigations | Threat models and least privilege | Threat model doc and linked fixes |
| **Customer communication** | Writes notes | Runs discovery and clarifies scope | Drives stakeholders and adoption | Meeting notes template and demo script |

## 💼 Portfolio, capstone, and templates

A strong FDE portfolio is not a list of toy apps. It is a small number of delivery artifacts that look like real customer deployments:
- A scoped problem statement and discovery notes.
- A one-page design doc with tradeoffs, rollout plan, and success metrics.
- Working code with tests.
- Deployment artifacts and operations runbooks.
- A short demo video and a written case study focused on measurable outcomes.

### Actionable FDE templates

Use these ready-to-fill templates in `templates/` for your capstone and interview prep:
- [`templates/discovery-brief.md`](./templates/discovery-brief.md) — 1-page problem statement, stakeholder map, success metrics, and risk register.
- [`templates/design-doc.md`](./templates/design-doc.md) — System design doc with Well-Architected tradeoffs, threat model, and phased rollout plan.
- [`templates/runbook-and-postmortem.md`](./templates/runbook-and-postmortem.md) — Production operations runbook + blameless incident RCA template.
- [`templates/readiness-tracker.md`](./templates/readiness-tracker.md) — Monthly self-assessment score log and portfolio/interview checklist.

### Skills-to-projects mapping

```mermaid
flowchart LR
  A[Customer discovery] --> P1[Problem brief + success metrics]
  B[System design] --> P2[Architecture doc + rollout plan]
  C[Backend engineering] --> P3[API service with tests]
  D[Frontend engineering] --> P4[UI that drives workflows]
  E[Data engineering] --> P5[Pipeline + quality checks]
  F[Cloud and IaC] --> P6[Terraform deploy + CI/CD]
  G[Security] --> P7[Threat model + mitigations]
  H[LLM deployment] --> P8[RAG or agent + eval harness]
  I[Operations] --> P9[Runbook + incident drill]
```

### Portfolio project ideas mapped to skills

| Project idea | What it proves | Skills covered | Output checklist |
|---|---|---|---|
| **Customer onboarding data pipeline** | Turning messy input into trusted tables | SQL, data validation, orchestration | Schema, quality checks, backfill plan |
| **Full-stack workflow app for a team** | Requirements to UI to API | React, TS, API design | UI, API, tests, user flows |
| **Integration hub** | Real enterprise pattern work | REST APIs, event patterns, retries | Connector docs, failure handling |
| **Cloud deploy kit** | Repeatable environments | Terraform, containers, cloud pillars | IaC repo, CI pipeline, cost notes |
| **Observability & incident drill** | Production readiness | Monitoring, RCA, runbooks | Runbook, postmortem, dashboard |
| **RAG assistant for internal docs** | Modern AI FDE core | Retrieval, evals, guardrails | Eval set, offline score, monitoring |
| **Agent workflow automation** | Agentic orchestration | Tool calling, MCP, workflow design | Orchestration graph, safety checks |

### Suggested capstone project

**Capstone title:** *Customer Operations Copilot* — an end-to-end deployed workflow system.

**Goal:** Simulate a realistic enterprise customer scenario where an operations team needs a single place to ingest operational data, run quality checks, trigger workflows, and use an AI copilot to answer questions with citations and audit logs.

**Why this capstone maps to FDE work:**
- Forces full-stack delivery and integration across multiple components.
- Forces production adoption thinking through explicit success metrics and a phased rollout plan.
- Exercises AI evaluation, guardrails, and observability when you include the optional LLM module.

#### Eight-milestone capstone plan

| Milestone | Scope | Deliverables | Acceptance criteria |
|---|---|---|---|
| 1 | Discovery | One-page problem brief, stakeholder map, success metrics | Clear MVP scope and non-goals |
| 2 | Data model | Postgres schema plus migrations | Constraints and indexes documented |
| 3 | Backend MVP | FastAPI service, CRUD plus auth | Tests for critical flows, CI passing |
| 4 | Frontend MVP | React UI with core workflows | Usable end-to-end demo |
| 5 | Data pipeline | Ingestion job plus quality checks | Data errors captured and visible |
| 6 | Deployment | Containers plus Terraform infra | One-click deploy and rollback |
| 7 | Ops hardening | Logs, metrics, dashboards, runbook | Incident drill write-up completed |
| 8 | AI module *(optional)* | RAG/agent assistant with eval harness | Offline eval and guardrail plan |

### Mock interview question examples and study strategies

| Interview type | Example question | What a strong answer includes |
|---|---|---|
| **Discovery & decomposition** | A customer wants an AI assistant that reduces support load. What do you do in week one? | Clarifying questions, success metrics, data access constraints, risk register, MVP plan, stakeholder cadence |
| **System design** | Design a secure deployment for a multi-tenant enterprise app with audit logs. | Threat model, tenant isolation, IAM & secrets handling, observability, rollout phases |
| **Coding** | Build an endpoint that supports pagination, filtering, and safe input validation. | Clean interfaces, tests, error handling, complexity analysis |
| **Debugging** | A deployment shows increased latency and errors after a change. Walk through triage. | Logs and metrics first, rollback plan, hypothesis-driven debugging, RCA write-up |
| **AI case** *(optional)* | Build RAG for policy docs. How do you evaluate and prevent unsafe answers? | Retrieval choices, evaluation set, grounding checks, refusal rules, monitoring and iteration |
| **Behavioral** | Tell me about a time you drove delivery under ambiguity. | Scope control, tradeoffs, communication cadence, learning and iteration |

#### Study strategies that work for FDE interviews
- **Write working, tested code under time pressure** rather than partial snippets—build a fast edit-compile-debug loop and test harness.
- **Narrate your tradeoffs out loud:** interviews evaluate structured reasoning and collaboration, not memorizing one "correct" answer.
- **Build a story bank:** for each project, write five concise stories—hardest bug, hardest stakeholder moment, biggest scope cut, biggest reliability failure, and biggest learning jump.
- **Build an evaluation habit** for AI-focused roles: always pair prototypes with an offline eval dataset, guardrails, and production monitoring.

## 📈 Career strategy, compensation, and progression

### Networking and positioning for FDE roles

Treat networking like pipeline building:
- Identify 30 target teams and 3 role families per company: *Forward Deployed Engineer*, *Forward Deployed Software Engineer*, *Customer Engineer / Technical Deployment Lead*.
- Reach out with artifacts, not aspirations—attach your one-page capstone brief and one design doc link.
- Ask for a specific kind of help: a 15-minute review of your scope and tradeoffs, or a mock discovery interview.
- Track outreach like a funnel: contacted → replied → call done → referral requested → referral submitted.

### Resume and LinkedIn tips (tailored to FDE)

- **Lead with customer outcomes:** Problem → constraints → what you built → deployment → adoption metric.
- **Show end-to-end ownership:** Mirror real FDE language from discovery through production rollout.
- **Add a "Deployment & Operations" section:** Highlight production stability, monitoring, CI/CD, and RCA experience.
- **Highlight codified patterns:** Note playbooks, reusable templates, or product feedback you turned into repeatable assets.
- **LinkedIn profile:** Use a clear headline (*Customer-Facing Engineer | Full-Stack & AI Production Deployments*), feature one case study, one demo video, and one architecture diagram, and replace tool lists with engineering decisions and tradeoffs.

### Compensation signals (as of 2026)

Compensation varies widely by company, geography, seniority, and whether the role sits in core engineering or professional services. Always verify current ranges against live postings and distinguish **base salary** from **total compensation (base + equity/bonus)**.

| Role / Source | Geography | Comp type | Reported range |
|---|---|---|---|
| OpenAI — Forward Deployed Engineer posting | US | Base + equity | $162K to $280K base + equity |
| OpenAI — Forward Deployed Software Engineer posting | US | Base + equity | $185K to $325K base + equity |
| Palantir — FDSE posting | US | Base + equity/bonus | $135,000 to $200,000 base + equity & incentives |
| Palantir — FDSE (Levels.fyi aggregate) | US | Total compensation | $171K to $415K TC (median ~$215K) |
| Databricks — AI Engineer (FDE) posting | US | Base / local pay range | $180,656 to $248,360 |
| Anduril — FDE posting | US | Base | $113,000 to $155,000 |
| India FDE snapshot (Glassdoor aggregate) | India | Annual base/cash | ₹10.5L to ₹16.7L (average ~₹13L) |

### Career progression patterns

Most organizations follow a ladder similar to:
1. **FDE / Forward Deployed Software Engineer** — Ship individual deployments from prototype to stable production.
2. **Senior FDE** — Own complex customer architectures, unblock high-stakes accounts, and codify playbooks.
3. **Staff / Lead FDE** — Own multi-deployment delivery, shape product roadmaps from field feedback, and mentor engineers.
4. **Manager, Forward Deployed Engineering** — Own customer delivery outcomes, hiring, and account-level strategy.

**Practical progression strategy:**
- **Year 1 goal:** Become the engineer who reliably takes a deployment from prototype to stable production and writes the reusable playbook.
- **Year 2 goal:** Own multi-deployment delivery and specialize in a high-value vertical (such as financial services, healthcare, or life sciences) or a core platform.
