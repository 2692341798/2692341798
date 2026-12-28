## Hi, I'm Qijun Huang

**Backend & AI Engineer | Software Engineer Intern at SendOS | Singapore**

I focus on reliable AI-agent systems and backend engineering: structured tool execution, authorization, distributed workflows, concurrency control, observability, and failure recovery. I build systems with explicit contracts, independently verifiable outcomes, and regression coverage.

[LinkedIn](https://www.linkedin.com/in/qijun-huang/) · [Email](mailto:huangqj73@gmail.com)

### Industry experience

**SendOS — Software Engineer Intern (Backend & AI Agent Engineering)** | Singapore

Developing core capabilities within an enterprise agent platform and a customer-facing conversational commerce application.

- **Agent decision workflows:** Designed and implemented core conversational decision logic in C#/.NET, covering open-ended multi-goal intent interpretation, structured outputs, typed tool actions, context preservation, and ambiguity handling. Developed multilingual and multi-intent evaluation cases to validate model behaviour.
- **Agent reliability and business controls:** Implemented catalogue-grounded reply validation and privacy-conscious guardrails. Integrated programmatic verification and explicit user confirmation for consequential operations; delivered features and regression fixes for cart consistency, delivery eligibility, and conversation recovery through UAT.
- **Multi-tenant authorization and observability:** Implemented tenant- and user-scoped connector ownership checks and negative-path regression tests. Contributed cross-service request correlation and asynchronous workflow tracing, with local verification.
- **Enterprise integrations:** Developed a Microsoft 365 connector for Outlook, Teams and OneDrive through Microsoft Graph and OAuth, including token renewal and revoked-access handling. Integrated domain services using OpenAPI-based tool contracts and human approval boundaries.
- **Mobile and resilience:** Delivered a React Native chat screen with shared web/native conversation logic and web UAT regression coverage. Developed shared interruption recovery, retry handling, stale-response isolation and lifecycle cleanup; native device acceptance remains in progress.

**Stack:** C#/.NET · TypeScript · React Native · Microsoft Graph · OAuth · OpenAPI · Docker

### Currently building

**FoodMind — local-first household cooking planner** · independent personal project · React, TypeScript, Python/FastAPI, SQLite, OR-Tools CP-SAT

Built a mobile-first application that turns selected recipes into a resource-constrained cooking plan for solo and collaborative household cooking. It is an independent implementation, separate from my earlier FoodMind team project.

- Model step dependencies, equipment capacities, active work and passive waits; coordinate interleaved cooking, preserve occupied resources during pauses, and replan remaining work as progress changes.
- Separate planning from execution and persistence. Compute CP-SAT forecasts outside the SQLite write transaction, then recheck authorization, revision and request receipts before committing with a conditional update. In three local synthetic contention trials, a concurrent write went from about 153–198 ms to 0.79–1.23 ms; this is not a production benchmark.
- Use versioned writes and durable meal receipts to reconcile stock exactly once per confirmed meal; reject stale or unauthorized changes, and verify rollback and concurrent requests.
- Add local recipe screenshot/text import with editable confirmation, pantry-based recommendations, weekly menus and shopping lists. CI and mobile-browser simulations cover the workflows (193 automated tests at the 27 December 2026 milestone); real cooking trials remain the next validation step.

**[Souflow](https://github.com/Dikkoo-s-Org/soulflow) — reliable coding-agent coordination** · core developer · TypeScript, Node.js, SQLite

- Built a workbench that turns a request into an acceptance-linked plan and GitHub issues, then coordinates concurrent native Codex sessions in separate workspaces.
- Prevent duplicate claims and dispatch; gate dependent work on accepted patches, keep durable receipts and checkpoints, and recover after interruption without silently repeating work.
- Recent work improved native Codex integration, recovery in the original session, and reviewable knowledge reuse with explicit scope and provenance. Use existing professional tools where they already solve the problem rather than rebuilding a full agent platform.

### Selected engineering work

**[FoodMind (team project)](https://github.com/foodmind-team/foodmind-intelligence) — constrained planning with an independent verifier**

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

Validated snapshot-scoped PostgreSQL backup and recovery against an isolated Worker, including material integrity and rejection of stale leases after recovery. These are local technical acceptance experiments; the full training product and production deployment remain unverified.

### Open-source and team contributions

- **[Wellness AI — merged RAG contribution](https://github.com/Terrence129/wellness-app-ai/pull/5):** added SQLite FTS5/BM25 retrieval with content-fingerprint index reuse, rebuild-and-replace indexing, bounded document loading and retrieval failure isolation.
- **[Earlier load-balanced OJ](https://github.com/2692341798/load-balanced-online-oj):** extended a course project with compile-node health checks and failover, multi-language judging, and Linux resource limits and privilege reduction.

### Background

NUS-ISS Graduate Diploma in Systems Analysis · B.Eng. Software Engineering, East China University of Technology

C#/.NET · TypeScript · Go · Python/FastAPI · C++ · SQL · SQLite · PostgreSQL · Redis · RabbitMQ · OR-Tools · Docker · GitHub Actions
