# Project Architecture: PaymentExchange and AGIO Investigation

Two connected backend projects. **PaymentExchange** is a Laravel crypto exchange and payments platform. **AGIO Investigation** is a separate Python service that investigates suspicious or stuck transactions in it. The diagrams below are Mermaid and render on GitHub.

- [1. PaymentExchange](#1-paymentexchange)
- [2. AGIO Investigation](#2-agio-investigation)
- [3. How the projects relate](#3-how-the-projects-relate)

---

## 1. PaymentExchange

Laravel 13 / PHP 8.4 backend with PostgreSQL, Redis, Laravel Horizon, Sanctum and an admin API. Users get quotes from external liquidity providers (Changelly, ChangeNOW, FixedFloat, SimpleSwap), deposit crypto, and receive the swapped asset. Deposits are detected through Tatum blockchain webhooks and scanning jobs. Every order moves through a locked, audited state machine, and financial events are published through a transactional outbox.

### 1.1 System architecture

```mermaid
flowchart LR
    Client["Web client / API consumer"]
    Admin["Admin / operator"]

    subgraph Laravel["Laravel app (PHP 8.4)"]
        API["REST API v1<br/>routes/api.php"]
        MW["Middleware<br/>throttle, Sanctum, jurisdiction,<br/>IdempotencyKey, webhook verification"]
        Svc["Services<br/>QuoteService, OrderService,<br/>LedgerService, ReconciliationService"]
        Router["Exchange layer<br/>LiquidityRouter, ProviderAdapterFactory"]
        Domain["Domain modules<br/>Ledger, Monitoring, Compliance,<br/>GuestReview, Audit"]
        Jobs["Queued jobs<br/>ExecuteProviderOrder, VerifyPayout,<br/>RecordBlockchainDeposit, ProcessWebhookEvent"]
        Sched["Scheduler<br/>routes/console.php"]
        Outbox["PublishOutboxEvents<br/>OutboxPublisherService"]
        InvAPI["Internal investigation API<br/>/internal/investigation/v1"]
    end

    subgraph Data["Data stores"]
        PG[("PostgreSQL<br/>orders, order_events, ledger,<br/>outbox_events, webhook_events")]
        Redis[("Redis<br/>cache, queues, Horizon,<br/>step-up tokens, metrics counters")]
    end

    subgraph External["External providers"]
        Prov["Liquidity providers<br/>Changelly, ChangeNOW,<br/>FixedFloat, SimpleSwap"]
        Tatum["Tatum<br/>blockchain webhooks and scanner"]
    end

    MQ{{"RabbitMQ<br/>exchange agio.events"}}
    Mon["Prometheus / Grafana / Loki<br/>.docker/monitoring"]

    Client --> API
    Admin --> API
    API --> MW --> Svc
    Svc --> Router --> Prov
    Svc --> PG
    Svc --> Domain
    Svc --> Jobs
    Jobs --> Redis
    Jobs --> Prov
    Jobs --> PG
    Prov -- "webhooks" --> API
    Tatum -- "signed webhooks" --> API
    Sched --> Jobs
    MW --> Redis
    Outbox --> PG
    Outbox --> MQ
    InvAPI --> PG
    Laravel -. "metrics" .-> Mon
```

### 1.2 Exchange order flow

The order is created from an accepted quote, funded by an on-chain deposit, executed at a provider, and finished only after the payout is verified. Each transition goes through `OrderService::transition()`, which takes a row lock (`lockForUpdate`), writes an `order_events` row and an `outbox_events` row in the same database transaction.

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant API as "Laravel API"
    participant Q as "QuoteService / OrderService"
    participant DB as "PostgreSQL"
    participant R as "Redis (cache and queue)"
    participant W as "Queue workers (Horizon)"
    participant T as "Tatum"
    participant P as "Liquidity provider"
    participant L as "LedgerService"

    U->>API: POST /v1/quotes then /quotes/{id}/accept
    API->>Q: validate amounts, networks, jurisdiction
    Q->>P: fetch rate via LiquidityRouter
    Q->>DB: store quote with short TTL
    U->>API: POST /v1/orders (X-Idempotency-Key)
    API->>R: Cache::add lock, replay check
    API->>Q: createFromQuote()
    Q->>DB: TX: order, order_events, outbox_events
    Q->>Q: ProvisionDepositAddress inline (queued retry on failure)
    API-->>U: 201 order awaiting_deposit with deposit address

    T->>API: POST /v1/webhooks/tatum/{network}
    API->>API: verify HMAC-SHA512, timestamp, IP allowlist
    API->>DB: store webhook_event
    API->>W: ProcessWebhookEvent
    W->>W: RecordBlockchainDeposit, check confirmations and amount tolerance
    W->>Q: markDepositDetected, markDepositConfirmed
    Q->>L: recordOrderSellLeg (registered users)
    Q->>W: dispatch ExecuteProviderOrder
    W->>P: create and poll provider execution
    P-->>API: webhook (signature verified)
    W->>Q: markProviderExecuted, markSettlementPending
    Q->>W: dispatch VerifyPayout
    W->>P: look up payout tx and verify on chain
    W->>Q: markPayoutVerified, complete
    Q->>L: recordOrderBuyLeg (registered users)
    Q->>DB: outbox_events row for each status change
```

Hold and error states exist for the unhappy path: `provider_hold`, `amount_mismatch`, `reconciliation_required`, then `failed`, `cancelled`, `refund_pending`, `refunded`. Guest orders skip the customer ledger legs, as noted in `OrderService`.

### 1.3 Redis: what it actually does

Redis is the production setting. `.env.docker`, `docker-compose.prod.yml` and `DEPLOYMENT.md` set `CACHE_STORE`, `QUEUE_CONNECTION` and `BROADCAST_CONNECTION` to `redis`, and `config/horizon.php` runs four queues. The default `.env.example` uses the `database` driver for cache, queue and sessions so the app runs locally without Redis.

```mermaid
flowchart TB
    Req["Incoming API request"] --> Thr["Rate limiters<br/>RateLimiter::for in AppServiceProvider"]
    Thr --> Idem{"IdempotencyKey middleware<br/>on POST /v1/orders"}

    Idem -- "response cached (24h)" --> Replay["Return cached response<br/>header X-Idempotency-Replayed"]
    Idem -- "lock held (30s)" --> Conf["409 IDEMPOTENCY_IN_FLIGHT"]
    Idem -- "Cache::add lock acquired" --> Handler["Controller runs"]
    Handler -- "2xx only" --> Store["Cache::put response"]

    subgraph RedisBox["Redis"]
        K1["idempotency:lock and idempotency:response keys"]
        K2["Read-through cache<br/>currencies, fee tiers, estimates,<br/>min amounts, popular pairs, dashboard stats"]
        K3["stepup:userId:action:sessionId<br/>(StepUpAuthService, 15 min TTL)"]
        K4["metrics:http:* counters<br/>(Cache::increment)"]
        K5["Stream tokens for order SSE"]
        K6["Horizon queues<br/>critical, high, default, low"]
    end

    Idem -.-> K1
    Store -.-> K1
    Handler -.-> K2
    Handler -.-> K3
    Handler -.-> K5
    Req -.-> K4
    Dispatch["Job dispatch<br/>ExecuteProviderOrder, VerifyPayout, ..."] --> K6
    K6 --> Hz["Horizon workers"]
    K4 --> Prom["AppMetricsCollector -> Prometheus"]
    Admin["Admin writes<br/>currencies, providers"] -- "CacheService / Cache::forget" --> K2
```

Cache entries have per-endpoint TTLs, for example 30 s for exchange estimates, 300 s for min amounts and popular pairs, and 3600 s for currencies and fee tiers. `HealthController` also pings the `redis` store directly.

### 1.4 Reconciliation and monitoring loop

```mermaid
flowchart LR
    S["Scheduler"] -->|"every minute"| A["SyncProviderStatuses<br/>poll active orders"]
    S -->|"every 2 min"| B["ScanPendingBlockchainDeposits"]
    S -->|"every 10 min"| C["ReconcileBlockchainDeposits<br/>missed webhooks, reorg checks"]
    S -->|"every 5 min"| D["RunSwapReconciliation<br/>payout missing, status mismatch,<br/>deposit mismatch, settlement stale"]
    S -->|"every 5 min"| E["DetectStuckSwaps<br/>operator alerts"]
    S -->|"daily"| F["ReconcileWalletBalances"]
    S -->|"every minute"| G["app:publish-outbox-events"]

    A --> OS["OrderService transitions"]
    D --> Cases[("reconciliation_runs and cases")]
    F --> Cases
    Cases --> Adm["Admin reconciliation views"]
    G --> MQ{{"RabbitMQ agio.events"}}
```

### 1.5 Design highlights

- **Row-locked state machine.** `OrderService::transition()` locks the order row and writes an append-only `order_events` record for every change.
- **Idempotency at several layers.** HTTP `X-Idempotency-Key` middleware (cache lock plus replay), a unique `(provider_id, provider_event_id)` guard for provider webhooks, and a database-backed `IdempotencyService` using a request fingerprint.
- **Webhook security.** Tatum webhooks use HMAC-SHA512 with constant-time comparison, a timestamp check, an IP allowlist and a dedicated rate limiter. Provider webhooks go through `VerifyProviderWebhook` (HMAC or RSA per provider).
- **Two-factor authentication.** TOTP and recovery codes (`Services/Security/TwoFactor`), with a stricter `2fa-verify` rate limiter.
- **Step-up auth and maker-checker.** `StepUpAuthService` keeps short-lived step-up tokens in the Redis cache. `ApprovalRequestService` implements approval requests for sensitive admin operations.
- **Double-entry ledger.** `Domain/Ledger` holds a balanced-journal posting service with idempotency keys, period locking, reversals and a trial balance. Its own header says it is a shadow build that no live flow calls yet. Live order legs go through the earlier `LedgerService`.
- **Reconciliation.** Pluggable sources (ledger, wallet balance, blockchain, provider logs, webhooks) and matchers (exact, provider reference, blockchain hash, amount and time window) produce reconciliation runs and cases.
- **Transactional outbox.** Events are written in the same transaction as the business change and published to RabbitMQ by a scheduled command with publisher confirms, retries and a dead-letter exchange.
- **Withdrawal holds.** Optional balance reservation (`WithdrawalHoldCoordinator`), gated by feature flags that default to off.
- **Compliance and risk.** Screening gate, jurisdiction checks, monitoring rules (address reuse, velocity, repeated cancellations and others) and risk cases.
- **Audit.** Financial audit entries with redaction, plus a read-only internal investigation API behind a feature flag, a service-token ability check and a service-identity check.

---

## 2. AGIO Investigation

Python 3.12 microservice (FastAPI, SQLAlchemy async, Alembic, aio-pika, httpx, PostgreSQL). It consumes events from RabbitMQ, pulls read-only evidence from the Laravel internal API, runs deterministic rules, and stores findings and reports for human review. An optional LLM layer (OpenAI, disabled by default) only explains the findings. It never changes financial data in Laravel.

### 2.1 Pipeline and data flow

```mermaid
flowchart LR
    subgraph PX["PaymentExchange (Laravel)"]
        OB[("outbox_events")]
        PUB["PublishOutboxEvents"]
        IAPI["Internal investigation API<br/>read-only GET"]
    end

    MQ{{"RabbitMQ<br/>agio.events"}}
    Q["Queue agio.investigation"]
    RQ["Retry queue agio.retry.60s"]
    DLQ["Dead letters agio.dead_letters"]

    subgraph PY["agio-investigation (FastAPI)"]
        CONS["InvestigationConsumer"]
        HND["handlers.py<br/>validate envelope"]
        INBOX[("event_inbox<br/>unique event_id")]
        ORCH["InvestigationOrchestrator"]
        INV["InvestigationService<br/>create or correlate"]
        EC["EvidenceCollector<br/>SHA-256 content hash"]
        RULES["RuleEngine<br/>5 analyzers"]
        LLM["LLMExplainer<br/>optional"]
        DB[("Investigation DB<br/>investigations, evidence_records,<br/>findings, reports, feedback")]
        ADM["Admin API /api/v1<br/>Bearer token"]
        RET["RetentionWorker"]
        OBS["Health, readiness,<br/>Prometheus metrics"]
    end

    OB --> PUB --> MQ --> Q --> CONS --> HND
    HND -- "valid" --> INBOX
    HND -- "malformed" --> DLQ
    RQ -. "TTL then back to agio.events" .-> MQ
    INBOX --> ORCH --> INV --> EC
    EC -- "Bearer service token, retries" --> IAPI
    EC --> DB
    EC --> RULES --> DB
    RULES --> LLM --> DB
    DB --> ADM
    RET --> DB
    OBS -.-> ADM
```

### 2.2 Event-to-report sequence

```mermaid
sequenceDiagram
    autonumber
    participant L as "Laravel outbox publisher"
    participant MQ as "RabbitMQ"
    participant C as "Consumer and handler"
    participant DB as "Investigation DB"
    participant O as "Orchestrator"
    participant EC as "EvidenceCollector"
    participant LA as "Laravel internal API"
    participant RE as "RuleEngine"
    participant X as "LLM (optional)"
    actor A as "Admin reviewer"

    L->>MQ: publish event envelope (confirm)
    MQ->>C: deliver to agio.investigation
    C->>DB: INSERT event_inbox ON CONFLICT DO NOTHING
    Note over C,DB: duplicate event_id is acknowledged and skipped
    C->>O: process_event()
    O->>DB: create or correlate investigation, status queued
    Note over O: only some order.status_changed statuses trigger one
    O->>DB: status collecting
    O->>EC: collect evidence for order or user
    EC->>LA: GET orders, timeline, blockchain, provider, ledger, reconciliation
    LA-->>EC: evidence or 404, timeout, unavailable
    EC->>DB: evidence_records with hash, or recorded as missing
    O->>DB: status analyzing
    O->>RE: analyze stored evidence
    RE->>DB: findings (idempotent by finding_code)
    O->>X: explain findings (only if provider enabled)
    X-->>O: structured output, facts validated against evidence ids
    O->>DB: final report, status completed or review_required
    A->>DB: GET findings, timeline, report via admin API
    A->>DB: POST feedback or request-review
```

### 2.3 Rule analyzers

```mermaid
flowchart TB
    EV[("Stored evidence")] --> ENG["RuleEngine"]
    ENG --> OA["order_analyzer<br/>amount mismatch, stuck status,<br/>deposit timeouts, missing evidence"]
    ENG --> BA["blockchain_analyzer<br/>over/underpaid deposit, duplicate tx hash,<br/>confirmation delay, payout address mismatch"]
    ENG --> PA["provider_analyzer<br/>execution failed or pending too long,<br/>amount mismatch, repeated failures"]
    ENG --> LA["ledger_analyzer<br/>missing journal, imbalance,<br/>pending or reversed journal"]
    ENG --> AA["account_analyzer<br/>KYC status, restricted account,<br/>open risk cases, flagged orders"]
    OA --> F[("investigation_findings")]
    BA --> F
    PA --> F
    LA --> F
    AA --> F
```

### 2.4 Design highlights

- **Read-only by design.** The service never writes to Laravel. It only calls GET endpoints with a service token, and its README states it never approves withdrawals, changes ledgers or makes compliance decisions.
- **Durable, idempotent ingestion.** Messages are stored in an `event_inbox` table with a unique `event_id` (`ON CONFLICT DO NOTHING`) before processing. Bad messages are NACKed without requeue to a dead-letter queue, and a consumer-side retry helper republishes with an `x-retry-count` header.
- **Evidence integrity.** Each evidence record stores a SHA-256 hash of its canonical JSON. Evidence that cannot be fetched is recorded as missing with a reason, and the investigation moves to `review_required` instead of silently passing.
- **Deterministic first, LLM second.** Rules produce findings. The LLM step is optional, non-fatal on failure, and facts that cite unknown evidence ids are dropped.
- **Resilient Laravel client.** Shared timeouts, bounded backoff on 5xx and network errors, typed errors, and logs that omit tokens.
- **Separate phases and sessions.** Investigation creation, evidence collection, analysis and reporting each use their own DB session, so a later failure does not roll back earlier work.
- **Operations.** Request-ID logging middleware, liveness and readiness probes (database is critical, RabbitMQ and Laravel degrade), Prometheus metrics, and a retention worker.

---

## 3. How the projects relate

```mermaid
flowchart LR
    PX["PaymentExchange<br/>Laravel, system of record"]
    AI["agio-investigation<br/>Python, read-only analysis"]
    AS["agio-sentinel<br/>TypeScript, AWS prototype"]

    PX -- "transactional outbox via RabbitMQ" --> AI
    AI -- "read-only GET, service token" --> PX
    PX -. "original design: outbox events<br/>(EventBridge, SQS)" .-> AS
```

- **PaymentExchange to AGIO Investigation** is the live path. Events leave Laravel through the outbox and RabbitMQ. Evidence comes back through the internal investigation API. Laravel stays the source of truth.
- **agio-sentinel** is an earlier, separate TypeScript project: a Serverless/AWS risk-scoring prototype (SQS worker Lambda, DynamoDB tables for assessments, cases, event state and audit, and an admin API). Its task list covers a Laravel outbox integration. The Laravel code in this repo no longer references EventBridge, and the data contract moved the broker to RabbitMQ, so the dotted link shows history only.
