## Hi, I'm Qijun Huang

I build backend systems and AI agents, and I spend most of my time on the parts that keep them honest: checks, failure handling, and clean recovery. Based in Singapore; currently a **Software Engineer Intern at SendOS**.

[LinkedIn](https://www.linkedin.com/in/qijun-huang/) · [Email](mailto:huangqj73@gmail.com)

### Currently building

**FoodMind — local-first household cooking planner** · independent personal project · React, TypeScript, Python/FastAPI, SQLite, OR-Tools CP-SAT

Built a mobile-first application that turns selected recipes into a resource-constrained cooking plan for one or two people. It is an independent implementation, separate from my earlier FoodMind team project.

- Model step dependencies, equipment capacities, active work and passive waits; coordinate interleaved cooking, preserve occupied resources during pauses, and replan remaining work as progress changes.
- Separate planning from execution and persistence. Compute CP-SAT forecasts outside the SQLite write transaction, then recheck authorization, revision and request receipts before committing with a conditional update. In three local synthetic contention trials, a concurrent write went from about 153–198 ms to 0.79–1.23 ms; this is not a production benchmark.
- Use versioned writes and durable meal receipts to reconcile stock exactly once per confirmed meal; reject stale or unauthorized changes, and verify rollback and concurrent requests.
- Add local recipe screenshot/text import with editable confirmation, pantry-based recommendations, weekly menus and shopping lists. CI and mobile-browser simulations cover the workflows; real cooking trials remain the next validation step.

**[Souflow](https://github.com/Dikkoo-s-Org/soulflow) — reliable coding-agent coordination** · core developer · TypeScript, Node.js, SQLite

- Built a workbench that turns a request into an acceptance-linked plan and GitHub issues, then coordinates concurrent native Codex sessions in separate workspaces.
- Prevent duplicate claims and dispatch; gate dependent work on accepted patches, keep durable receipts and checkpoints, and recover after interruption without silently repeating work.
- Recent work improved native Codex integration, recovery in the original session, and reviewable knowledge reuse with explicit scope and provenance. Use existing professional tools where they already solve the problem rather than rebuilding a full agent platform.

### Industry experience

**SendOS — backend and AI-agent engineering**

- Built the part of an AI ordering assistant that works out what the customer wants (C#/.NET). The old version matched keywords to drop each message into one of eight fixed categories. In mine, the model lists everything the customer asked for, keeps conditions from earlier in the chat and notes what is still unclear, inside the model call it already makes to pick tools, so it costs no extra call. Code checks the result before anything runs. My test cases cover mixed requests, changed minds, vague messages, Singlish and Chinese.
- Made it safe to put in front of customers. Phone numbers, addresses and other personal details are hidden from the model. A reply that names a dish, price or dietary claim the menu data doesn't back up is rewritten or held back. The AI never places, pays for or cancels an order; only the customer's tap does.
- Let the AI use our own services (brand guidelines, a media library, image generation) the same way it uses a customer's connected apps: each service publishes an OpenAPI description, and anything that changes data needs a person's approval.
- Earlier: built the Microsoft 365 connector (Outlook, Teams, OneDrive) and features for the React Native mobile app.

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
