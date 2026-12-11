# Backend catalog README — Showcase rubric

Apply the **Showcase** axis to server-side catalog entries. Business context belongs in a **short** Project Description opener only.

## Portfolio intent

Each section should help a reader answer: "What hard engineering did Profusion do here that I could reuse?"

Prefer **mechanism + tradeoff + evidence** over feature names. Example pattern: "Likes increment a counter row and append an event log; friend activity reads a denormalized edge table so feed fan-out stays O(followers) not O(events)."

## Required showcase dimensions

Flag a **blocking** gap when the README mentions the topic but omits technical substance below.

### Architecture and complexity

- Diagram of **major runtime components** and data stores (Mermaid or image). The overview diagram must reflect real service count and boundaries, not a single-box sketch for a multi-service system.
- Label what is **horizontally scalable** vs singleton, and what is replicated (read replicas, multi-region, sharded).
- Service list must tie each service to its **data ownership** and primary integration edges.

### Scale and SLOs

- **Traffic**: orders of magnitude (DAU/MAU, peak RPM/QPS, burst behavior) or state that metrics were not collected and should be added.
- **Latency**: typical and tail (p95/p99) for critical paths, or how measured.
- **Reliability**: uptime/SLA target or incident posture; error budget if known.
- **Data growth**: DB size, event/log volume, retention; archival or TTL strategy.

### Observability and operations

- How logs and metrics are collected, searched, and alerted on.
- Dashboards or SLO monitors used during deploys and incidents.
- On-call or escalation path if documented elsewhere, link it.

### Performance and data design

- **Caches** (Redis/memory/CDN): what keys, invalidation, isolation between tenants/envs, and **impact of loss** (what breaks or slows).
- **Hot paths**: denormalization, batching, indexes, cursor pagination, materialized views—name the problem complexity avoided.
- **Feeds and rankings**: how computed (precompute vs on read), personalization, refresh latency, fan-out limits.
- **Engagement metrics** (likes, shares, impressions): write path, aggregation, query patterns, cardinality/storage.
- **Subscriptions / paywall**: entitlement check path, caching, fraud/chargeback/validation hooks (especially third-party billing SDKs). State client-chosen vendor; focus on **integration engineering** (webhooks, idempotency, reconciliation).

### Security and isolation

- AuthN/AuthZ model, secrets (Vault/KMS), tenant isolation, rate limiting: **where implemented** (gateway, app, Redis, WAF) and policy shape.
- PII handling and audit if relevant.

### Deploy and resilience

- Deploy model: blue/green, canary, rolling; need for maintenance window or not.
- **Rollout monitoring** and rollback behavior when metrics regress.
- **Ingestion/resilience** patterns: retries, dead-letter, idempotency keys—tie to concrete stores/queues.

### Third-party and client choices

- Billing, CMS, analytics: note **client selection** briefly; spend words on validation, failure modes, and operational burden Profusion owned.
- **Automation built outside the delivery team** (for example client-operated release bots): at most one line on transferable agentic **process** experience; do not count as a flagship achievement unless Profusion designed or operated it.

## Challenges section

Challenges must be **engineering problems**, not delivery hygiene.

Use `challenge-antipatterns.md`. Acceptable challenges: migrations at scale, backfill correctness, perf regressions, security hardening, cross-service consistency, vendor SDK constraints—described in **tech terms** (idempotency, dual-write, lock contention), not only domain nouns.

## Tone checks (suggestions, not always blocking)

- Feature changelog lists without a technical sentence each → suggest rewrite.
- Marketing superlatives without numbers → suggest cut or add evidence.
- Long client brand storytelling → suggest shorten to one contextual paragraph.