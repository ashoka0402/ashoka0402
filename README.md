<div align="center">
  <img src="assets/header.svg" width="100%" alt="Harshit Singh — Software engineering, AI infrastructure, distributed systems" />
  <p><a href="mailto:ashoka0402har@gmail.com"><img src="https://img.shields.io/badge/EMAIL-0E7C9E?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a> <a href="https://www.linkedin.com/in/harshit-singh-a830b3285/"><img src="https://img.shields.io/badge/LINKEDIN-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a> <a href="https://github.com/ashoka0402?tab=repositories"><img src="https://img.shields.io/badge/PROJECTS-161B22?style=for-the-badge&logo=github&logoColor=white" alt="Repositories" /></a></p>
  <p><b>Building reliable automation, AI infrastructure and distributed systems.</b></p>
  <p>Final-year B.Tech CSE · Pune, India · Open to 2027 graduate engineering roles</p>
</div>

## Currently building — Runspell

<div align="center">
  <a href="https://github.com/ashoka0402/Runspell."><img src="assets/runspell-banner.svg" width="100%" alt="Runspell — Intelligence meets reliable execution" /></a>
  <p><img alt="Active development" src="https://img.shields.io/badge/Active%20development-0E7C9E?style=flat-square" /> <img alt="AI-assisted workflows" src="https://img.shields.io/badge/AI-assisted%20workflows-12233D?style=flat-square" /> <img alt="Reliability first" src="https://img.shields.io/badge/Reliability%20first-12233D?style=flat-square" /></p>
  <p><b>Intelligence designs. Runspell executes.</b></p>
  <p><a href="https://github.com/ashoka0402/Runspell.">Source code</a> · <a href="https://github.com/ashoka0402/Runspell.#architecture">Architecture</a> · <a href="https://github.com/ashoka0402/Runspell./blob/main/docs/FIRST_WORKFLOW.md">First workflow</a> · <a href="https://github.com/ashoka0402/Runspell./blob/main/docs/MVP_PROGRESS.md">Development progress</a></p>
</div>

**What if AI could carry out real work as reliably as traditional software?**

That's the question driving my most ambitious project. Runspell turns natural-language business requests into editable, validated workflows. I'm particularly excited by the engineering challenge of making an AI-generated plan safe to execute, recoverable when something fails, and inspectable after the fact.

<div align="center">
  <img src="assets/runspell-execution.svg" width="100%" alt="Animated conceptual Runspell workflow: prompt, review and validate, activate version, deterministic or browser/API execution, evidence and recovery" />
  <p><sub>Illustrated execution model — not a recording of a live product run.</sub></p>
</div>

| Engineering focus | Design |
| :--- | :--- |
| **Hybrid Execution** | AI-assisted planning and typed, deterministic action contracts; API-first, browser when needed. |
| **GHOST / validation** | Validate the workflow and review proposals before activation or dispatch. |
| **Durable runtime** | Immutable versions, idempotent admission, transactional outbox and recovery boundaries. |
| **Flight Recorder** | Capture execution receipts and replay evidence; distinguish simulated and observed outcomes. |
| **Human control** | Explicit activation, approval boundaries and visible uncertainty around external actions. |

**Where it stands today:** Visual editor, Fastify API, PostgreSQL persistence, Gemini planning adapter, local validation/mock execution and Flight Recorder are present. Live browser/API provider acceptance, production deployment and connected trigger/approval controls remain open.

<p><img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" /> <img alt="React" src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=white" /> <img alt="React Flow" src="https://img.shields.io/badge/React%20Flow-12233D?style=flat-square" /> <img alt="Fastify" src="https://img.shields.io/badge/Fastify-161B22?style=flat-square&logo=fastify&logoColor=white" /> <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-316192?style=flat-square&logo=postgresql&logoColor=white" /> <img alt="Gemini" src="https://img.shields.io/badge/Gemini-4285F4?style=flat-square&logo=googlegemini&logoColor=white" /> <img alt="Trigger.dev" src="https://img.shields.io/badge/Trigger.dev-12233D?style=flat-square" /> <img alt="Playwright" src="https://img.shields.io/badge/Playwright-2E8555?style=flat-square&logo=playwright&logoColor=white" /></p>

## Engineering impact

<img src="assets/engineering-impact.svg" width="100%" alt="Approximately 50% less manual labeling time; eight Pulse routing strategies; six Runspell action contracts; two hackathon finalist recognitions" />

| Evidence | What it represents |
| :--- | :--- |
| **~50% less manual labeling time** | Reported internship outcome after YOLO-assisted pre-annotation. |
| **8 routing strategies** | Current Pulse runtime, including EWMA and least-connections routing. |
| **6 action contracts** | Runspell's typed registry, not six qualified live integrations. |
| **2 finalist recognitions** | Smart India Hackathon 2024 and PAN-IIT Imagine 2025. |

**Performance lab:** Pulse provides a repeatable independent-process benchmark for normal, degraded and recovery phases. [Benchmark runner and evidence](https://github.com/ashoka0402/Adaptive-L7-Load-Balancer#benchmarking-and-evidence). Historical results are retained separately; I do not claim current throughput or latency guarantees without a fresh measured run.

<img src="assets/section-about.svg" width="100%" alt="About" />

I'm a final-year Computer Science student interested in the engineering behind intelligence: how systems coordinate work, handle failures, manage state and remain observable as complexity grows.

<img src="assets/terminal.svg" width="100%" alt="Engineering terminal: building Runspell, researching systems, open to graduate roles" />

> **Engineering philosophy:** Make intelligence useful. Make execution reliable. Make failures understandable.

<img src="assets/section-experience.svg" width="100%" alt="Industry experience" />

### AI Backend Engineering Intern · Ethara AI
`Remote` · `2026`

- Built FastAPI infrastructure for RLHF data collection and multimodal evaluation.
- Developed annotation APIs, task orchestration and dataset management for multiple annotation schemas.
- Integrated YOLO-assisted pre-annotations, reducing manual labeling time by approximately 50% while retaining human quality control.
- Collaborated with ML engineers on collection, validation and export of preference data for downstream training.

<img src="assets/section-projects.svg" width="100%" alt="Selected engineering projects" />

### [Pulse — Adaptive L7 Load Balancer](https://github.com/ashoka0402/Adaptive-L7-Load-Balancer)
<sub>NETWORKING · RESILIENCE · OBSERVABILITY</sub>

**Problem:** Fixed routing policies can overload slow or failing backends when workload conditions change.

**Solution:** An asynchronous FastAPI/HTTPX reverse proxy with eight routing strategies, EWMA latency and outstanding-request scoring, health probes, circuit breakers, bounded admission and safe retries.

**Evidence:** Independent HTTP traffic generator, controlled failure and capacity experiments, live monitoring, Prometheus/Grafana, and a reproducible adaptive-routing benchmark.

[Architecture](https://github.com/ashoka0402/Adaptive-L7-Load-Balancer#system-architecture) · [Experiments](https://github.com/ashoka0402/Adaptive-L7-Load-Balancer#interactive-demonstrations) · [Benchmarks](https://github.com/ashoka0402/Adaptive-L7-Load-Balancer#benchmarking-and-evidence)

<p><img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" /> <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" /> <img alt="HTTPX" src="https://img.shields.io/badge/HTTPX-333333?style=flat-square" /> <img alt="asyncio" src="https://img.shields.io/badge/asyncio-12233D?style=flat-square" /> <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" /> <img alt="Prometheus" src="https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white" /> <img alt="Grafana" src="https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white" /></p>

---

### [PR Review Agent](https://github.com/ashoka0402/pr-review-agent)
<sub>AGENTIC TOOLING · EVENT-DRIVEN BACKENDS</sub>

**Problem:** Automated code review must handle noisy findings, repeated webhooks and concurrent pull request updates.

**Solution:** A GitHub App combining diff analysis, Bandit scans, complexity checks and bounded LLM refinement, with queueing and PR/commit-SHA idempotency.

**Evidence:** Inline review comments, risk scores, duplicate-review prevention, Docker packaging and operational logging.

<p><img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" /> <img alt="OpenAI" src="https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white" /> <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" /> <img alt="Bandit" src="https://img.shields.io/badge/Bandit-12233D?style=flat-square" /> <img alt="GitHub Apps" src="https://img.shields.io/badge/GitHub%20Apps-181717?style=flat-square&logo=github&logoColor=white" /></p>

---

### [GraphRAG vs Simple RAG](https://github.com/ashoka0402/GraphRAG-vs-SimpleRAG)
<sub>RETRIEVAL SYSTEMS · EXPERIMENTAL EVALUATION</sub>

**Problem:** Graph retrieval adds complexity; when does that complexity actually help?

**Solution:** Compare graph and vector retrieval with identical ingestion, hybrid retrieval, reranking and a query classifier for relational versus simpler questions.

**Evidence:** Local, global and hybrid retrieval modes; evaluation with RAGAS and graph-specific metrics.

<p><img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" /> <img alt="ChromaDB" src="https://img.shields.io/badge/ChromaDB-12233D?style=flat-square" /> <img alt="NetworkX" src="https://img.shields.io/badge/NetworkX-12233D?style=flat-square" /> <img alt="spaCy" src="https://img.shields.io/badge/spaCy-09A3D5?style=flat-square&logo=spacy&logoColor=white" /> <img alt="Streamlit" src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" /></p>

## Open-source tools

### [venvkill](https://github.com/ashoka0402/venvkill) — Python environment cleaner

A CLI for discovering Python environments, estimating disk usage, ranking cleanup candidates and previewing cleanup actions. Includes metadata analysis, interactive terminal UI and JSON export.

<p><a href="https://pypi.org/project/venvkill/"><img src="https://img.shields.io/pypi/v/venvkill?style=flat-square&color=0E7C9E" alt="PyPI version" /></a> <a href="https://github.com/ashoka0402/venvkill"><img src="https://img.shields.io/badge/SOURCE-GitHub-181717?style=flat-square&logo=github" alt="Source code" /></a></p>

```bash
pip install venvkill
venvkill scan
```

## Engineering notebook — currently exploring

| Research direction | Questions I am working through |
| :--- | :--- |
| Workflow orchestration | How do DAG schedulers, immutable versions and durable state machines interact? |
| Agent reliability | How do we validate plans and separate simulated evidence from external effects? |
| Distributed systems | Where should retries, idempotency, backpressure and failure isolation live? |
| Browser automation | How can typed action contracts, session isolation and reliable evidence improve execution? |
| Inference engineering | How do model routing, batching and scheduling affect latency and cost? |
| Observability | How can execution traces and receipts make failures diagnosable? |

[Runspell development notes](https://github.com/ashoka0402/Runspell./tree/main/docs) · [Pulse architecture](https://github.com/ashoka0402/Adaptive-L7-Load-Balancer/blob/main/ARCHITECTURE.md)

<img src="assets/section-toolkit.svg" width="100%" alt="Technical toolkit" />

<div align="center">
  <img src="https://skillicons.dev/icons?i=py,cpp,ts,fastapi,nodejs,react,postgres,redis,docker,linux,git,prometheus&perline=12&theme=dark" alt="Core engineering toolkit" />
</div>

| Area | Technologies |
| :--- | :--- |
| Languages | Python, C++, TypeScript, SQL |
| Backend & systems | FastAPI, Fastify, REST, asyncio, HTTPX, Redis, PostgreSQL, Docker, Linux |
| AI & retrieval | LLMs, RLHF, Gemini, RAG, GraphRAG, PyTorch, ChromaDB |
| Frontend & operations | React, React Flow, Git, Prometheus, Grafana |

<img src="assets/section-education.svg" width="100%" alt="Education and recognition" />

**Bharati Vidyapeeth (DU) College of Engineering, Pune**  
B.Tech Computer Science and Engineering · 2023–2027 · CGPA 8.30

<p><img alt="SIH 2024 — Finalist" src="https://img.shields.io/badge/SIH%202024%20%E2%80%94%20Finalist-0E7C9E?style=flat-square" /> <img alt="PAN-IIT Imagine 2025 — Finalist" src="https://img.shields.io/badge/PAN-IIT%20Imagine%202025%20%E2%80%94%20Finalist-0E7C9E?style=flat-square" /></p>

Competitive programming: [LeetCode](https://leetcode.com/ashoka0402) · [Codeforces](https://codeforces.com/profile/ashoka0402)

<img src="assets/section-activity.svg" width="100%" alt="GitHub activity" />

<div align="center">
  <p><img height="160" src="https://github-readme-stats.vercel.app/api?username=ashoka0402&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=00D9FF&icon_color=00D9FF&text_color=C9D1D9&cache_seconds=86400" alt="GitHub stats" /> <img height="160" src="https://github-readme-stats.vercel.app/api/top-langs/?username=ashoka0402&layout=compact&langs_count=6&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=00D9FF&text_color=C9D1D9&cache_seconds=86400" alt="Repository languages" /></p>
  <p><a href="https://github.com/ashoka0402?tab=overview">View contribution activity on GitHub</a></p>
</div>

<img src="assets/section-contact.svg" width="100%" alt="Let's connect" />

<div align="center">
  <p><b>Let's build something that works beyond the demo.</b></p>
  <p>Open to internships and 2027 graduate roles in backend, AI infrastructure, automation and systems engineering.</p>
  <p>Interested in discussing workflow reliability, early Runspell feedback or engineering opportunities.</p>
  <p><a href="mailto:ashoka0402har@gmail.com"><img src="https://img.shields.io/badge/EMAIL-0E7C9E?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a> <a href="https://www.linkedin.com/in/harshit-singh-a830b3285/"><img src="https://img.shields.io/badge/LINKEDIN-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a></p>
  <img src="assets/footer.svg" width="100%" alt="" />
</div>
