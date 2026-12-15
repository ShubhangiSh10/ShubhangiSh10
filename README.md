<div align="center">

# Shubhangi Sharma

### Full-Stack Software Engineer — Applied AI · Data Engineering · Enterprise Systems

**I design and ship secure, data-intensive systems — from relational pipelines to AI-assisted automation — for environments where correctness isn't optional.**

AI & Full-Stack Development Intern · National Informatics Centre Services Incorporated (NICSI), MeitY · Government of India · IIT Madras

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ShubhangiSh10)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/your-handle)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:connectwithshubhangi@gmail.com)

<!-- Replace /in/your-handle with your actual LinkedIn profile URL before publishing. -->

</div>

<br>

## Engineering philosophy

I build full-stack applications, data pipelines, and AI-assisted workflows that hold up under real operational load — not demo-ware. My work at NICSI spans enterprise interfaces, relational data integration under a government-grade compliance posture, reporting automation, and role-based access control enforced server-side, not just hidden in the UI.

I think in terms of **invariants, failure modes, and audit trails** before I think in terms of frameworks. A feature isn't done when it renders correctly — it's done when it's correct under concurrent writes, legible to the next engineer, and defensible to an auditor.

> Shipping fast and shipping safely aren't in tension if you design the data model and the access boundary first.

**What I optimize for, in order:** correctness → security → maintainability → velocity.

<br>

## Technology ecosystem

<table>
<tr><td width="50%" valign="top">

**Languages & foundations**

<img src="https://skillicons.dev/icons?i=py,ts,js,html,css" alt="Python, TypeScript, JavaScript, HTML, CSS" />

Python · TypeScript · JavaScript · SQL

**Frontend engineering**

<img src="https://skillicons.dev/icons?i=react,vue,vite,tailwind" alt="React, Vue, Vite, Tailwind" />

React · Vue.js · TanStack Query · Vite · Accessible, state-driven UI architecture

**Backend & APIs**

<img src="https://skillicons.dev/icons?i=fastapi,flask,spring" alt="FastAPI, Flask, Spring" />

REST API design · Celery (async task orchestration) · JWT · Server-enforced RBAC · Spring Boot integration

</td><td width="50%" valign="top">

**Data & persistence**

<img src="https://skillicons.dev/icons?i=postgres,redis,sqlite" alt="PostgreSQL, Redis, SQLite" />

PostgreSQL (schema design, migrations) · Redis (caching, queues) · SQLite · ETL & reconciliation pipelines

**Applied AI & machine learning**

![Pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)

Time-series forecasting · LLM API integration · Model evaluation & comparison · Jupyter-based experimentation

**Infrastructure & quality**

<img src="https://skillicons.dev/icons?i=docker,nginx,git,github,linux" alt="Docker, Nginx, Git, GitHub, Linux" />

Docker Compose · Playwright (E2E automation) · Test-driven validation · Technical documentation

</td></tr>
</table>

<br>

## Professional engineering experience

**AI & Full-Stack Development Intern — National Informatics Centre Services Incorporated (NICSI)**
*July 2026 – Present · New Delhi, India*

Working across four production-bound systems inside a government services organization, where every workflow carries financial, HR, or compliance weight — not just UX polish.

### Project monitoring & financial analytics
`React` `TypeScript` `Python (ETL)` `PostgreSQL` `REST APIs`

- Built project and financial interfaces covering purchase orders, vendor billing, and real-time project balance tracking.
- Designed ingestion and reconciliation scripts that normalize heterogeneous ERP exports into consistent, queryable reporting views — closing gaps between source-of-truth ledgers and dashboard figures.
- Operated within a **server-enforced** role-based access model, where permission checks live in the API layer, not the client — closing the most common RBAC bypass vector.

### HR, attendance & reporting automation
`React` `TypeScript` `PostgreSQL` `Docker`

- Built biometric CSV/XLSX import pipelines with employee mapping, leave ledger reconciliation, and month-lock workflows that prevent retroactive tampering with finalized attendance periods.
- Automated bilingual (English/Hindi) Monthly Progress Report generation with PDF/XLSX output, replacing a manual compilation process.

### Enterprise invoicing & approval workflows
`React` `TypeScript` `Vite` `REST APIs`

- Built interfaces for proforma invoices, multi-project linking, and project execution forms used in live financial approval chains.
- Implemented role-gated approval interfaces where state transitions are validated against the requester's role at every step, not just at entry.

### Financial guarantee register modernization
`Data migration` `Validation` `Relational persistence`

- Digitized legacy financial guarantee registers and migrated vendor records into a normalized relational schema, preserving amendment histories and closure tracking without data loss.
- Designed validation rules to catch malformed legacy records before they entered the new system of record.

*Organizational source code, internal architecture, and underlying data remain private and confidential. The above describes professional contributions within a team context, not sole ownership or production certification.*

<br>

## Selected public engineering projects

### [Vehicle Parking Management System](https://github.com/ShubhangiSh10/MAD2_22f2000167)
**Full-stack architecture · Asynchronous processing**

A multi-user application with distinct user and administrator workflows, relational persistence, and background job processing. Uses Redis as a message broker and Celery for asynchronous task execution — chosen specifically to keep request/response cycles fast while heavier operations (exports, notifications) run off the critical path.

`Python` `Flask` `Vue.js` `SQLite` `Redis` `Celery`

### [Cinema Audience Forecasting](https://github.com/ShubhangiSh10/Cinema-Audience-Forecasting-MLP)
**Machine learning · Time-series forecasting**

End-to-end forecasting pipeline: exploratory data analysis, feature engineering, comparative evaluation across multiple model families, and recursive multi-step forecasting against historical audience data — with explicit attention to how error compounds across forecast horizons.

`Python` `pandas` `NumPy` `scikit-learn`

### [LLM Analysis Quiz Solver](https://github.com/ShubhangiSh10/llm-analysis-quiz-solver)
**Applied AI · Browser automation · API integration**

Automates analytical quiz workflows by combining structured LLM prompting with programmatic browser interaction — treating the LLM as one component in a pipeline with deterministic steps around it, rather than the whole system.

`Python` `FastAPI` `Playwright` `LLM APIs`

### [LLM Application Deployment](https://github.com/ShubhangiSh10/llm-deployment-project1)
**Generative AI · Application automation**

Explores AI-assisted application generation and deployment workflows, focused on what it takes to move an LLM-generated artifact from prototype to something actually runnable.

`Python` `LLM APIs`

<br>

## Academic foundation & leadership

**Indian Institute of Technology Madras** — BS in Data Science and Applications *(ongoing)*
- Diploma in Programming · Diploma in Data Science

**Leadership & recognition**
- Cultural Event Coordinator, Paradox'23 — Certificate of Recognition
- House Group Leader — Certificate of Appreciation

<br>

## GitHub activity

<div align="center">
<img width="48%" src="https://github-readme-stats.vercel.app/api?username=ShubhangiSh10&show_icons=true&theme=transparent&hide_border=true" alt="GitHub activity statistics" />
<img width="48%" src="https://github-readme-stats.vercel.app/api/top-langs/?username=ShubhangiSh10&layout=compact&theme=transparent&hide_border=true&langs_count=8" alt="Languages in public repositories" />
</div>

*Language statistics describe repository composition, not proficiency.*

---

<div align="center">

**Open to:** Software engineering roles · Full-stack applications · Applied AI · Data engineering

[**Get in touch →**](mailto:connectwithshubhangi@gmail.com)

</div>
