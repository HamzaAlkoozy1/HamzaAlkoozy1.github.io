# Hamza Alkoozy — Software Engineer & Component Lead | AI-Native Full Stack Developer | PHP, Laravel, React.js | FinTech & Payments

hamza.alkoozy@outlook.com · https://www.linkedin.com/in/hamza-alkoozy-05603b126 · Dubai, UAE · GMT +4

## Summary

I am a backend-focused full stack developer with 6+ years of experience in PHP, Laravel, MongoDB, SQL and React. Today I build and maintain a high-volume, multi-brand platform for wallets, payments, rewards and marketing automation. Its data holds billions of rows and grows by millions of new rows a day. My focus is money correctness at that scale: no customer is paid twice or paid more than they should be, across retries, crashes and parallel workers. I also run AI coding agents through a governed workflow that I designed. It has rules with reasons, hard limits, and required money and performance reviews before any task closes.

## Top strengths

- **Money correctness at scale (hard skill).** I build wallet and reward paths that stay safe across retries, parallel workers and crashes between writes. I use locks without database transactions, exact decimal math and per-currency totals.
- **Data and query performance on very large collections (hard skill).** I set and enforce query and index rules for collections with billions of rows: indexed date bounds, no unbounded reads, and sorts that use only index fields. Reports run on a read replica, ClickHouse or snapshots, never on live aggregation.
- **Root-cause debugging in production (hard skill).** I found a quadratic loop that saturated every core on a production server, and a silent write-skip bug inside the MongoDB ORM. In both cases I fixed the cause and then wrote a rule so the same bug cannot come back.
- **Governed AI engineering workflow (hard skill).** I run coding agents with layered rule files, hard limits, "stop and ask" on business decisions, required money and performance review gates, persistent memory, and a task board the agent drives.
- **Escalating business decisions instead of guessing (soft skill).** I keep code choices and business meaning apart. Any question about what a number means or who qualifies goes to the owner in plain words, with options and a recommendation. Each decision is logged in a decision register.

## Experience

### Full Stack Web Developer — Modsoft Technology AI Applications and Services Co. L.L.C. · Aug 2024 – Present · Dubai, UAE

- I work on a high-volume, multi-brand platform for wallets, payments, rewards and marketing automation. The platform has several backend services built with PHP, Laravel, MongoDB, ClickHouse, Redis and RabbitMQ.
- I built asynchronous job pipelines with queues and Supervisor for reliable wallet operations and financial transactions. I worked on wallet systems for deposits, withdrawals, balance reconciliation and transactional consistency.
- I designed MongoDB schemas, aggregation pipelines and snapshot-based statistics for high-volume reporting. I wrote query and index rules for collections with billions of rows and millions of new rows a day.
- I found and fixed a quadratic loop in a high-traffic endpoint that saturated every core on a production server. After a framework upgrade, I also root-caused a bug that silently stopped wallet balances and cached statistics from saving.
- I built marketing-automation features: scheduled journey triggers with caps, paced sending and paid-once rewards, customer segmentation with change tracking, and member export. I also built self-repair for data drift between MongoDB and ClickHouse.
- I designed my own AI engineering workflow with agent rules, custom skills, hooks, memory, a task board, and required money-safety and performance reviews for every change.

### Full Stack Developer — ASTUDIO · Apr 2024 – Aug 2024 · Dubai, UAE

- Optimized SQL queries to speed up search in the ERP system.
- Integrated OpenAI ChatGPT to parse emails into deals automatically.
- Built backend form-builder logic to add or remove fields dynamically, using the EAV model for the job module.

### Full Stack Web Developer | Component Lead — Veer UAE · Jun 2022 – Dec 2023 · Dubai, UAE

- Led the Digital Monitoring and Scraper component and guided the team through the integration and validation of data sources.
- Set up a task scheduler for the Scraper component on Google Cloud to improve the efficiency and reliability of the system.
- Built a user authentication and authorization microservice with PHP and JWT.
- Improved the Scraper with a content-extraction microservice written in Python.

### Full Stack Web Developer — Veer UAE · Oct 2020 – Jun 2022 · Dubai, UAE

- Upgraded the client dashboard with bar and pie charts (Chart.js), responsive on all platforms.
- Built complex reports exported to Excel, with multi-table queries, filters and aggregations.
- Worked with cross-functional teams in agile, using Git, Jira and Bitbucket.

### Front-End Web Developer — Freelance · Oct 2019 – Aug 2020

- Designed and built web app interfaces with React and Next.js.
- Built responsive features with HTML, CSS, JavaScript and Bootstrap.

## Key projects

### Fixing a CPU-saturating hot path
- **Problem:** A high-traffic endpoint pushed every core of a production server to full load during live traffic.
- **What I built:** I traced the cause to a quadratic loop over a large catalog and replaced the nested scan with a single linear pass. I then wrote a performance rule: every change states its complexity, with no collection calls inside loops and no full catalog loads per request.
- **Why it mattered:** CPU returned to normal. The rule now runs on every change as part of my performance review, so the same pattern is caught before it ships.

### Root-causing a silent write-skip bug
- **Problem:** After a framework upgrade, wallet balances and cached statistics stopped saving. There was no error and no log.
- **What I built:** I traced the bug into the MongoDB ORM. It compared exact-decimal values with loose equality, so every change looked like "no change". I added a shared compare method for every such cast. I also added a rule that tests must check a fresh read from the database, not the model in memory.
- **Why it mattered:** Balances save again. The same class of bug can no longer hide behind a test that only reads the in-memory model.

### Scheduled triggers for the marketing-automation engine
- **Problem:** Operators needed journeys that start on a schedule, not only on a customer event, without overloading the platform or paying a reward twice.
- **What I built:** I built a scheduled journey trigger with a cap on how many customers enter, paced sending and paid-once reward actions. It is part of a journey engine with trigger, profile check, action, delay, stop and conversion steps.
- **Why it mattered:** Large scheduled sends are rate-limited, and each reward is paid once.

### Self-repair for analytics data drift
- **Problem:** Analytics data in ClickHouse could drift away from the source records in MongoDB.
- **What I built:** I built drift self-repair for the sync between MongoDB and ClickHouse. It was supported by sync deduplication, a duplicate alert, query performance logging and a short-lived read cache.
- **Why it mattered:** Drift between the two stores is detected and repaired by the system itself, instead of waiting for someone to notice a wrong report.

### Review gates for AI-written code
- **Problem:** An AI agent writes a large share of my code, fast. That speed raises the risk of money and load bugs.
- **What I built:** I wrote two required reviews. The money review has checks for retries, redelivery, two workers at once, a crash between writes and reverse paths. The performance review checks reads, writes, CPU and memory per run and per day. Both are required steps on every task.
- **Why it mattered:** No task closes without both reviews, and risky changes come with a test that proves the riskiest number.

## Skills

| Area | Strong (proven) | Growing |
|---|---|---|
| Backend | PHP 8, Laravel, REST API design, queues and jobs, event-driven architecture, RabbitMQ, Redis, JWT auth microservices, Python (content-extraction service) | Go, gRPC |
| Data and databases | MongoDB, aggregation pipelines, index design (ESR rule), query optimization, read replicas, ClickHouse, OLAP, pre-aggregation and snapshots, backfills, SQL query optimization, multi-table reporting, EAV model | PostgreSQL, transaction isolation, partitioning |
| Money and payments correctness | wallets, idempotency, paid-once effects, distributed locking, race conditions, exact decimal math, multi-currency (per-currency totals), affiliate commission, rewards and promotions engine | double-entry ledger, outbox pattern, sagas, compliance basics (KYC, AML) |
| Performance and reliability | performance engineering, Big-O analysis, N+1 removal, write amplification checks, capacity planning, incident response, root cause analysis, safe rollouts, dry-run then apply, per-brand options with unchanged defaults, multi-tenant SaaS, Ubuntu, Supervisor, cron schedulers | load testing (k6), profiling in production, OpenTelemetry, Prometheus, Grafana, SLO / SLI, AWS / GCP, Docker, Kubernetes, Terraform |
| AI engineering | Claude Code, agentic coding, context engineering, CLAUDE.md rule files, agent skills, hooks, MCP (as a user), AI code review gates, human-in-the-loop, agent memory, code knowledge graph | building MCP servers, LLM APIs, RAG, evals, agent security |
| Frontend | React, Next.js, React with Vite, JavaScript, HTML, CSS, Bootstrap, Chart.js, responsive dashboards | — |
| Leadership and communication | component lead, code review standards, decision register, rollout runbooks, API docs (Postman), client, operator and frontend guides | design docs, mentoring, spoken presentations |

## AI engineering

I run AI coding agents as part of my own daily work. I do not trust the agent; I build the system around it.

- **Rule files with reasons.** I keep layered rule files at personal, platform and service level. Each rule carries its reason, and often the date of the incident behind it, so the agent can apply it to cases the rule does not name.
- **Learning loop.** Every incident becomes a written rule the same day. Examples are the quadratic loop, the silent decimal save, and a docblock that was trusted over the code ("code is the only source of truth").
- **Hard limits.** The agent has hard limits on commits, servers and private data.
- **Stop and ask.** The agent never picks a default on a business or money decision. It states the question in plain words, lists the options with a recommendation, and waits for a human answer. Each answer is logged in a decision register.
- **Review gates.** A money review and a performance review are required before any task closes. Risky changes show a failing test first, then the passing test after the fix.
- **Memory.** A curated memory index with topic notes. Facts that become standing rules move into the rule files and leave memory.
- **Task board.** A React/Vite board that the agent drives through a command-line tool and hooks. It tracks cards, chunks, rollout steps, review steps and open questions.
- **Reusable skills.** Custom skills for reviews, guides, an offline API explorer, handoff and stash, task close-out and backups.
- **Testing the tool.** I checked which sub-agents load my rules and changed how I brief the ones that do not.
- **Reviewable changes.** Plan first, one logical change per chunk, a short summary on top, and a one-line commit message. I commit myself.

## Soft skills

- **Escalates business decisions instead of guessing.** I stop on any question about what a number means or who qualifies, ask it in plain words with options and a recommendation, and log the answer in a decision register.
- **Writes for other people.** I write client guides, operator guides, frontend guides and Postman collections, and I built an offline API explorer for handing features to the frontend team.
- **Leads a component team.** At Veer UAE I led the Digital Monitoring and Scraper component and guided the team through integrating and validating data sources.
- **Turns incidents into rules.** After each production incident, I fix the root cause and then write a rule with its reason, so the same mistake is caught next time.
- **Protects every brand from surprises.** On a multi-brand platform, I deliver behavior changes as operator options whose default is today's behavior, so a brand that never touches the option sees no change.
- **Keeps work reviewable.** I plan first, deliver one logical change at a time, and write clear rollout steps for each release.

## Education and languages

- Bachelor's degree, Information Technology (Software Engineering and Information), Tishreen University, 2013 – 2019
- Arabic — native
- English — professional (B2)

Source: https://hamzaalkoozy1.github.io/
© 2026 Hamza Alkoozy · All rights reserved
