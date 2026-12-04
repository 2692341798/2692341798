## Hi, I'm Qijun Huang

I build backend systems and AI agents, and I spend most of my time on the parts that keep them honest: checks, failure handling, and clean recovery. Based in Singapore; currently a **Software Engineer Intern at SendOS**.

[LinkedIn](https://www.linkedin.com/in/qijun-huang/) · [Email](mailto:huangqj73@gmail.com)

### Currently building

**[souflow](https://github.com/DikkooXie/souflow) — a workbench that runs coding agents on a project** · core developer · TypeScript, Node 22, SQLite

You give it one request. It writes the plan, breaks it into GitHub issues, and has local Codex sessions work through them until each has a PR ready for review.

- Before any work starts, it checks that the requirements, the plan and the issues all point to the same acceptance criteria. If something is missing, it stops and says what.
- Two people can't grab the same issue. When two accounts claimed one issue at the same moment, only one got it and the agent ran once.
- Several Codex sessions share one account and run side by side. An issue that depends on another waits until that patch is approved, then builds on it.
- A crash loses nothing. After a forced restart it picks up the same batch and the patches waiting for review, and it has handed work from one Mac to another across a dropped connection.
- 276 commits and 45 test files since November 2026.

### Industry experience

**SendOS — backend and AI-agent engineering**

- Built the part of an AI ordering assistant that works out what the customer wants (C#/.NET). The old version matched keywords to drop each message into one of eight fixed categories. In mine, the model lists everything the customer asked for, keeps conditions from earlier in the chat and notes what is still unclear, inside the model call it already makes to pick tools, so it costs no extra call. Code checks the result before anything runs. My test cases cover mixed requests, changed minds, vague messages, Singlish and Chinese.
- Made it safe to put in front of customers. Phone numbers, addresses and other personal details are hidden from the model. A reply that names a dish, price or dietary claim the menu data doesn't back up is rewritten or held back. The AI never places, pays for or cancels an order; only the customer's tap does.
- Let the AI use our own services (brand guidelines, a media library, image generation) the same way it uses a customer's connected apps: each service publishes an OpenAPI description, and anything that changes data needs a person's approval.
- Earlier: built the Microsoft 365 connector (Outlook, Teams, OneDrive) and features for the React Native mobile app.

### Selected engineering work

**[FoodMind cooking planner](https://github.com/foodmind-team/foodmind-intelligence) — constrained planning with an independent verifier**

Owned the cooking-planner feature across the agent, Spring Boot backend, web and Android clients, and AWS staging delivery.

- Turn 1–6 recipes into a coordinated timeline with LangGraph and OR-Tools CP-SAT. Keep LLM interpretation separate from deterministic scheduling and safety checks.
- Optimize completion time, dish holding time, and a task-switching proxy in priority order; retain earlier feasible results when later optimization cannot finish.
- Verify schedules independently of the solver using task dependencies, timing checks, and sweep-line resource-capacity checks. Distinguish a timeout from proven infeasibility, with bounded repair and confirmation paths.

**[InkWords](https://github.com/2692341798/InkWords) — evidence-backed learning content**

Built a Go-based platform that turns repositories and documents into knowledge pages, quizzes, and courses.

- Validate chapter claims against evidence IDs and require code blocks to match source evidence or lab artifacts. Hard quality-gate failures block chapter assembly.
- Use staged drafting, review and targeted repair; run long generation and export tasks through RabbitMQ with SSE progress.
- Track token usage and cache hits, and bound model concurrency to make generation costs and failures observable.

**[C++ message broker](https://github.com/2692341798/Message_Queue) — messaging internals**

Implemented direct, fanout and topic routing, acknowledgement tracking, and durable message storage with Muduo, Protobuf and SQLite. Queue data uses length-prefixed records, invalidation and compaction; topic wildcard matching uses dynamic programming.

**[ECUT Computer Association OnlineJudge](https://github.com/DL-Association-for-Computing-Machinery/OnlineJudge) — worker coordination and isolation**

Developing PostgreSQL-backed submissions, idempotent receipts and task leases, with mTLS worker authentication, lease-scoped material access and integrity checks. GNU++17 sandbox experiments and handover/failure-path integration tests support the design.

Status: M0 technical experiments; the complete training product and overall M0 acceptance remain in progress. Not a production deployment.

### Open-source and team contributions

- **[Wellness AI — merged RAG contribution](https://github.com/Terrence129/wellness-app-ai/pull/5):** added SQLite FTS5/BM25 retrieval with content-fingerprint index reuse, rebuild-and-replace indexing, bounded document loading and retrieval failure isolation.
- **[Earlier load-balanced OJ](https://github.com/2692341798/load-balanced-online-oj):** extended a course project with compile-node health checks and failover, multi-language judging, and Linux resource limits and privilege reduction.

### Background

NUS-ISS Graduate Diploma in Systems Analysis · B.Eng. Software Engineering, East China University of Technology

C#/.NET · TypeScript · Go · Python · C++ · SQL · PostgreSQL · Redis · RabbitMQ · Docker · GitHub Actions
