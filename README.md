<div align="center">

# Hey, I'm Karthik Gubba

### I build AI systems: agents, retrieval pipelines, and the evaluation that proves they work

![Typing SVG](https://readme-typing-svg.herokuapp.com?font=JetBrains+Mono&size=22&duration=3000&color=00F5FF&center=true&vCenter=true&width=700&lines=Building+Production+AI+Systems;Designing+Agentic+Workflows;Engineering+Retrieval+%26+RAG+Pipelines;Testing+AI+Systems+Until+They+Break)

</div>

---

## Who I am

```yaml
Name: Karthik Gubba
Role: AI Engineer / Applied ML
Education: B.Tech CSE (Data Science), 2023-2027
Location: Hyderabad, India

Focused on right now:
  - Tool-calling LLM agents (LangGraph)
  - Hybrid retrieval: FTS + pgvector + reranking
  - LLM and agent evaluation
  - Automated code migration with verification
  - Reliable, measurable AI engineering
```

---

## Experience

### AI Developer Intern, VISWAM.AI
`May 2025 - June 2025`

- Worked on **Telugu LLM development**, part of a research collaboration with **Meta and IIIT Hyderabad**
- Built NLP pipelines for a low-resource Indian language
- Handled model evaluation, dataset curation, and fine-tuning workflows

---

## Projects

### ClearHire.AI: Agentic Career Intelligence & Retrieval

> A career agent backed by a hybrid search engine, built to be measured rather than guessed at.

- **8-tool LangGraph agent** with PostgreSQL checkpoints, persistent preferences, 3-state eligibility, resume-span citations, bounded tool calls, and approval-gated tailoring
- **ATS ingestion pipeline** (25+ listings per query) with incremental ingestion and content hashing
- **2-channel retrieval:** PostgreSQL full-text search + versioned pgvector HNSW embeddings, fused with reciprocal rank fusion (RRF) and cross-encoder reranking
- **Benchmarked 5 retrieval configurations** on Recall@K, NDCG@K, and P95 latency
- Requisition freshness checks, tenant-scoped retrieval, and durable Redis workers on a FastAPI backend

```text
Python | FastAPI | LangGraph | PostgreSQL | pgvector | Redis | Sentence Transformers
```

---

### TraceFault: AI Evaluator Assurance & Failure Investigation

> Who evaluates the evaluator? An assurance framework that checks whether AI test suites can actually catch failures.

- Evaluator-assurance framework across **4 domains**: SQL, RAG, tool agents, tabular ML
- Separates outcome/state oracles, fault-validity witnesses, and blinded meta-adjudication
- Controlled replay and single-variable interventions to localize failures and detect evaluator false passes
- Evidence-backed release gates and reproducible experiment receipts
- Harness of 25 SQL seed cases, 5 tiers, 30 adversarial scenarios, with DeepEval and Llama 3.3 70B judging

```text
Python | Pytest | HTTPX | DeepEval | LLM-as-a-judge | Fault injection
```

---

### LegacyLift: AI-Assisted Modernization & Functional Verification

> Migrating legacy code is easy to demo and hard to trust. This one proves equivalence.

- Automated migration of **3 Redmine 4.2.10 issue workflows** from Ruby on Rails to FastAPI/SQLAlchemy
- Source/runtime evidence retrieval, structured LLM code generation, and bounded repair
- **Docker-based differential verification** across 4 dimensions: API responses, database state, authorization, and audit events
- Historical full-suite run: **437 passing tests**
- **10/10 issue-update scenarios verified** (6 guidance, 4 held-out) via reproducible source/target replay
- Human approval step and export of verified migration artifacts

```text
Python | FastAPI | SQLAlchemy | Docker | Pytest | Playwright
```

---

### AskData: LLM-Powered Analytics & Text-to-SQL (Team Project)

> Natural language to SQL across three data engines. I owned the frontend and the LLM integration.

- Integrated **Groq LLM APIs** into a FastAPI/Next.js analytics platform for natural-language queries across **MySQL, PostgreSQL, and MongoDB**
- Built **10+ reusable Next.js components** for authentication, dashboards, visualization, and export
- Built a **4-stage LLM workflow visualizer** exposing intent interpretation, query generation, validation, and result synthesis for pipeline-level debugging

🌐 **Live:** https://ask-data-gilt.vercel.app/

```text
Next.js | FastAPI | Groq | MySQL | PostgreSQL | MongoDB
```

---

## Stack

**Languages & Backend:** Python, SQL, OOP, FastAPI, REST APIs, Pydantic, SQLAlchemy, HTTPX

**LLM & Agents:** LangGraph, tool calling, persistent memory, RAG, structured outputs, prompt engineering, Groq, Gemini

**Information Retrieval:** Sentence Transformers, embeddings, PostgreSQL FTS, pgvector, HNSW, RRF, cross-encoder reranking

**ML & Evaluation:** scikit-learn, Pandas, NumPy, Recall@K, NDCG@K, ROC-AUC, DeepEval, LLM-as-a-judge, fault injection

**Data & Reliability:** PostgreSQL, MySQL, SQLite, MongoDB, Redis, Docker, Git, GitHub Actions, CI/CD, Pytest, Playwright

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-black?style=for-the-badge)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![ScikitLearn](https://img.shields.io/badge/ScikitLearn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![NextJS](https://img.shields.io/badge/NextJS-black?style=for-the-badge&logo=nextdotjs)

---

## GitHub Stats

<div align="center">

[![GitHub Streak](https://streak-stats.demolab.com?user=karthik-009g&theme=github-dark-blue&hide_border=true&date_format=j%20M%5B%20Y%5D)](https://git.io/streak-stats)

[![Karthik's GitHub Activity Graph](https://github-readme-activity-graph.vercel.app/graph?username=karthik-009g&theme=github-compact&hide_border=true&area=true)](https://github.com/ashutosh00710/github-readme-activity-graph)

</div>

---

## Certifications

| Certification | Issuer | Level |
|---|---|---|
| SQL | HackerRank | Advanced |
| Data Analysis with Python | IBM | - |
| Databases & SQL for Data Science | IBM | - |
| AI / ML | NASSCOM | Gold |
| Cloud Computing | NASSCOM | Gold |
| Introduction to LLMs | Google Cloud | - |

---

## Reach me

📍 Hyderabad, India
📧 gubbakarthikg@gmail.com
🔗 https://github.com/karthik-009g
🔗 https://www.linkedin.com/in/karthik-gubba-521114288

---

<div align="center">

### Build systems you can explain.

</div>
