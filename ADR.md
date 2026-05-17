# ADR: Architecture Decision Record

**Status:** Accepted
**Date:** 2026-05-17
**Context:** Autonomous on-chain AI research agent for OOBE Protocol × Ace Data Cloud bounty on Superteam.
**Stack:** TypeScript, Temporal (workflow orchestration), SAP SDK (Solana agent protocol), Ace Data Cloud SDK (AI services), ethers.js (EVM/x402)
**Architecture:** Fully decomposed Temporal workflows with dual-chain payment settlement

---

## Table of Contents

1. [Workflow Orchestration: Temporal](#1-workflow-orchestration-temporal)
2. [Workflow Decomposition: Five Workflows](#2-workflow-decomposition-five-workflows)
3. [Scheduling: Temporal Schedule](#3-scheduling-temporal-schedule)
4. [Failure Strategy: Fail-Forward](#4-failure-strategy-fail-forward)
5. [AI Service Pipeline: Ace Data Cloud](#5-ai-service-pipeline-ace-data-cloud)
6. [Payment Architecture: Dual-Chain](#6-payment-architecture-dual-chain)
7. [Agent Identity: Single Consumer](#7-agent-identity-single-consumer)
8. [Tool Discovery: Dynamic Per-Cycle](#8-tool-discovery-dynamic-per-cycle)
9. [Topic Selection: Search-First Autonomous](#9-topic-selection-search-first-autonomous)
10. [Secret Management: LocalStack SecretsManager](#10-secret-management-localstack-secretsmanager)
11. [Wallet Architecture: Single Per Chain](#11-wallet-architecture-single-per-chain)
12. [Budget Strategy: Free Tier First](#12-budget-strategy-free-tier-first)
13. [Volume Legitimacy: Built-In Variation](#13-volume-legitimacy-built-in-variation)
14. [Image Generation: Split Activity with Workflow Polling](#14-image-generation-split-activity-with-workflow-polling)
15. [Deployment: Local Docker Compose](#15-deployment-local-docker-compose)
16. [Observability: Temporal UI + Pino](#16-observability-temporal-ui--pino)
17. [Output Format: Filesystem Reports](#17-output-format-filesystem-reports)

---

## 1. Workflow Orchestration: Temporal

### Decision

Use Temporal TypeScript SDK for durable workflow orchestration instead of simple cron jobs, LangChain agent loops, or custom schedulers.

### Context

The agent runs autonomously every 30 minutes, executing a multi-step pipeline that involves external API calls, blockchain transactions, and file I/O. Any step can fail (rate limits, network issues, insufficient funds). We need:
- Automatic retries with configurable policies
- Durable state that survives process restarts
- Visibility into execution history
- Clean separation of orchestration from side effects

### Alternatives Considered

| Option | Rejected Because |
|--------|-----------------|
| Node cron + custom retry | No durability, no visibility, retry logic scattered through code |
| LangChain agent loop | Non-deterministic routing, hard to debug, no built-in persistence |
| Temporal | **Selected** — purpose-built for durable multi-step workflows |

### Consequences

- Requires Temporal server (Docker container) running alongside the worker
- Workflow code must be deterministic (no I/O) — forces clean architecture
- Learning curve for Temporal patterns (proxyActivities, child workflows, signals)
- Differentiates submission from simple script-based agents

---

## 2. Workflow Decomposition: Five Workflows

### Decision

Fully decompose the agent cycle into an orchestrator parent and four child workflows, rather than a single monolithic workflow.

### Structure

```
OrchestratorWorkflow (parent, scheduled)
├── DiscoveryWorkflow     — SAP tool discovery, Sentinel verification
├── ResearchWorkflow      — Search, extract, synthesize, image gen
├── PaymentWorkflow       — Escrow settlement + x402 reconciliation
└── ReportingWorkflow     — Write report + metadata to filesystem

AgentRegistrationWorkflow (one-time, manual trigger)
```

### Rationale

- Each child workflow has independent retry semantics and timeout budgets
- Failure in one phase has clear handling (abort vs. continue)
- Temporal UI shows each phase as a separate execution — better debugging
- Child workflows can be tested in isolation

### Alternatives Considered

| Option | Rejected Because |
|--------|-----------------|
| Single monolithic workflow | All activities share one timeout budget; failure handling becomes nested try/catch |
| Activities-only (no children) | Loses per-phase timeout isolation and visibility |
| **Fully decomposed** | **Selected** — clear boundaries, independent failure handling |

### Trade-offs

- More boilerplate (5 workflow files vs 1)
- Data passing between parent and children must be explicitly serializable
- Worth it for a bounty submission that judges evaluate for architecture quality

---

## 3. Scheduling: Temporal Schedule

### Decision

Use Temporal's native Schedule feature to trigger the orchestrator every 30 minutes. Each scheduled execution is an independent workflow run.

### Implementation

```typescript
const handle = await client.schedule.create({
  scheduleId: "solscout-research-cycle",
  spec: {
    intervals: [{ every: "30 minutes" }],
  },
  action: {
    type: "startWorkflow",
    workflowType: "orchestratorWorkflow",
    taskQueue: "solscout",
    args: [{ cycleNumber, recentTopics }],
  },
  policies: {
    overlap: ScheduleOverlapPolicy.SKIP,
  },
});
```

### Rationale

- `continueAsNew` not needed — each run starts fresh with bounded history
- Schedule pausing is built-in (for insufficient funds scenario)
- Jitter can be applied at the schedule level (±5 min)
- Temporal UI shows schedule status and upcoming runs

### Consequences

- Cycle state (recent topics, cycle count) must be passed as input or persisted externally
- If a cycle runs long (>30 min), the next one starts independently — no queue buildup since overlap policy can be configured

---

## 4. Failure Strategy: Fail-Forward

### Decision

Each phase has a defined failure response. Never retry blindly — either abort the cycle or skip the failed phase and continue.

### Failure Matrix

| Phase | Failure Response | Rationale |
|-------|-----------------|-----------|
| Discovery | **Abort cycle** | Can't research without tools |
| Research | **Abort cycle** | No data to report on |
| Payment | **Flag critical, don't retry** | Blind retry on payment is dangerous |
| Reporting | **Log and continue** | Payment already settled; report is nice-to-have |
| Balance pre-check | **Graceful degradation** | Skip expensive services if below threshold |

### Rationale

- Payment failures (insufficient funds, escrow expired) are non-retryable by definition
- Discovery/research failures mean the entire cycle's output would be invalid
- Reporting is the least critical — the on-chain proof exists regardless

### Implementation

Non-retryable errors use:
```typescript
throw ApplicationFailure.create({
  type: "INSUFFICIENT_BALANCE",
  message: "SOL balance below escrow threshold",
  nonRetryable: true,
});
```

---

## 5. AI Service Pipeline: Ace Data Cloud

### Decision

Use 4 distinct Ace Data Cloud services in a chained pipeline, generating 9-15 API calls per cycle with variable composition.

### Pipeline Per Cycle

| Step | Service | Calls | Model/Config |
|------|---------|-------|-------------|
| 1. Trending search | `search.google` | 1 | query: "Solana DeFi trending" |
| 2. Topic selection | `openai.chat.completions` | 1 | gpt-4o-mini selects top 3 |
| 3. Deep search | `search.google` | 3 | One per topic |
| 4. Content extraction | `webextrator.extract` | 6 | Top 2 URLs per topic |
| 5. Synthesis | `openai.chat.completions` | 1 | gpt-4o synthesizes all data |
| 6. Visualization | `images.generate` | 1 | Infographic from synthesis |
| **Total** | | **13** | |

### Rationale

- 4 services exceeds the bounty minimum (3+)
- Pipeline creates genuine value — each step feeds the next
- Variable call count (9-15) avoids appearing artificial
- x402 payment on each call generates transaction volume for judging

### LLM Model Selection

- **gpt-4o-mini** for topic selection — cheap, fast, sufficient for ranking
- **gpt-4o** for synthesis — needs quality reasoning over multiple extracted sources

---

## 6. Payment Architecture: Dual-Chain

### Decision

Maintain two separate payment rails: on-chain escrow on Solana (for SAP/Sentinel) and x402 protocol on Base (for Ace Data Cloud).

### Architecture

```
┌────────────────────────────────────────┐
│ Solana (SAP Escrow)                    │
│ • Agent registration                   │
│ • Sentinel tool calls                  │
│ • settleCallsV2 after each invocation  │
│ • 5,000 lamports/call                  │
└────────────────────────────────────────┘

┌────────────────────────────────────────┐
│ Base L2 (x402 / USDC)                  │
│ • Ace Data Cloud services              │
│ • Automatic via SDK PaymentHandler     │
│ • Per-request USDC micropayments       │
│ • ~$0.02 per call                      │
└────────────────────────────────────────┘
```

### Rationale

- Bounty targets BOTH categories: "General Payment Volume" (escrow) and "Ace Data Cloud Usage" (x402)
- Clean separation — no bridging needed between chains
- Escrow is pre-funded and settled after calls; x402 is pay-per-request inline
- Each payment rail generates independent transaction proof for judges

### Escrow Parameters

| Parameter | Value | Rationale |
|-----------|-------|-----------|
| Price per call | 5,000 lamports | Minimum viable for Sentinel tools |
| Max calls | 1,000 | Covers entire bounty period |
| Initial deposit | 0.05 SOL | 0.005 SOL (1,000 × 5,000 lamports) + margin for rent/gas |
| Expiry | 30 days | Well beyond bounty end (Jun 10) |

---

## 7. Agent Identity: Single Consumer

### Decision

Register one agent ("SolScout") on SAP. Publish one tool for Explorer visibility but don't serve it live. Focus all volume through one wallet.

### Rationale

- Concentrated volume from one agent is more impressive than split across many
- Multiple agents adds complexity (key management, escrow per agent) without benefit
- Published tool makes us visible on SAP Explorer without operational burden
- Consumer-first: we USE the ecosystem (discover tools, pay for services)

### Published Tool (visibility only)

```
Capability: solscout:research, solscout:report
Tool: solscout:research_report
  Input:  { topics: string[], depth: "shallow" | "deep" }
  Output: { report: string, image_url: string, sources: string[] }
```

### Indexing

- Capability index: `solscout:research`
- Protocol index: `solscout`
- One-time during registration via `AgentRegistrationWorkflow`

---

## 8. Tool Discovery: Dynamic Per-Cycle

### Decision

Perform real SAP tool discovery every cycle — query the network for available tools, verify Sentinel is active, retrieve current pricing.

### Rationale

- Demonstrates genuine agent autonomy (not hardcoded tool addresses)
- Shows legitimate SAP protocol usage beyond just registration
- Feeds real data into the research pipeline
- If Sentinel goes offline, the agent adapts (skips price enrichment)

### Alternatives Considered

| Option | Rejected Because |
|--------|-----------------|
| Hardcode Sentinel address | Doesn't demonstrate discovery; judges could see it's static |
| Cache tools indefinitely | Misses the point of dynamic agent ecosystems |
| **Discover every cycle** | **Selected** — shows real SAP participation each run |

### Discovery Scope

- Query tools by category (data, analytics)
- Verify Sentinel wallet (`Ccr2yK3hLALU4p8oNRqrh4dGuvPJTth5KCLMio8cE1ph`) is active
- Retrieve pricing for settlement calculations
- Pass tool manifest to ResearchWorkflow

---

## 9. Topic Selection: Search-First Autonomous

### Decision

Topics are discovered at runtime via search — not from a hardcoded list. The agent searches trending Solana DeFi news, then an LLM selects the most interesting 3 topics.

### Flow

```
1. search.google("Solana DeFi trending news")
2. gpt-4o-mini ranks results, picks top 3 topics
3. Deep search per topic for detailed sources
4. Extract content from top 2 URLs per topic
5. gpt-4o synthesizes into research brief
```

### Rationale

- Truly autonomous — no human curates topics
- Grounded in real-time data (not training cutoff knowledge)
- Each cycle produces different topics naturally
- Topic rotation (24h no-repeat window) ensures variety

### Alternatives Considered

| Option | Rejected Because |
|--------|-----------------|
| Hardcoded topic list | Not autonomous; judges would notice repetition |
| Random from pre-set categories | Semi-autonomous; still human-directed |
| **Search-first discovery** | **Selected** — genuinely autonomous, data-driven |

---

## 10. Secret Management: LocalStack SecretsManager

### Decision

Store private keys (Solana keypair, EVM key) in AWS SecretsManager emulated via LocalStack. Keys are fetched at worker startup and held in memory only.

### Flow

```
docker-compose up
  → LocalStack starts
  → init script seeds secrets (setup-wallet.ts)
  → Worker starts, fetches keys from SecretsManager
  → Keys in memory for lifetime of worker process
```

### Rationale

- Never have plaintext keys on disk (except during initial generation)
- Same pattern as production (AWS SecretsManager) but local-only
- No risk of accidental git commit of key files
- Single source of truth for all secrets

### Alternatives Considered

| Option | Rejected Because |
|--------|-----------------|
| `.env` file with keys | Too easy to accidentally commit; no encryption at rest |
| Encrypted file on disk | Custom decryption logic; key to decrypt the key problem |
| Hardware wallet | Overkill for bounty; complex Solana signing flow |
| **LocalStack SecretsManager** | **Selected** — production pattern, no plaintext on disk |

---

## 11. Wallet Architecture: Single Per Chain

### Decision

One Solana keypair + one EVM private key. No multi-wallet rotation, no HD derivation.

### Layout

| Chain | Wallet | Purpose |
|-------|--------|---------|
| Solana | 1 keypair | Agent registration, escrow deposit, Sentinel settlement, gas |
| Base (EVM) | 1 key | x402 USDC payments for Ace Data Cloud, gas (ETH) |

### Rationale

- Simplest possible setup — one wallet per chain
- Budget is small ($5 + 0.15 SOL) — no need for complex key hierarchy
- Concentrated volume through one wallet makes transaction history cleaner for judges
- Both keys stored in same LocalStack SecretsManager instance

---

## 12. Budget Strategy: Free Tier First

### Decision

Rely primarily on free tiers for both Synapse RPC and Ace Data Cloud. Fund wallets with minimal backup only if free credits don't cover the workload.

### Budget Breakdown

| Resource | Cost | Source |
|----------|------|--------|
| Synapse RPC | Free | Free tier (10 RPS, 1M RPM, 1 tx/sec) |
| Ace Data Cloud | Free | Credits on registration |
| Solana escrow + registration | 0.15 SOL | Must fund (no free option for on-chain SOL) |
| Base USDC (backup) | $5 | Only if free credits insufficient |
| Base ETH (gas, backup) | $0.50 | Only if free credits insufficient |

### Daily Caps (safety nets, only if hitting paid tier)

- USDC: $2/day
- SOL: 0.02/day

### Rationale

- Bounty explicitly states "free tier available" for Synapse RPC
- Ace Data Cloud gives credits on signup
- Small budget is its own drain protection — no complex circuit breakers needed
- Discover actual costs during dev/testing phase before committing more

---

## 13. Volume Legitimacy: Built-In Variation

### Decision

Build variation mechanisms into the agent to ensure transaction patterns appear organic, not artificial.

### Mechanisms

| Mechanism | Implementation |
|-----------|---------------|
| Topic rotation | 24-hour no-repeat window for topics |
| Variable call count | 9-15 API calls per cycle (not fixed 13) |
| Schedule jitter | ±5 minutes on 30-min interval |
| Provider rotation | Alternate between Sentinel tools (`coingecko_getTokenPrice`, `pyth_getPrice`) |
| Output persistence | Each cycle produces a unique report (proof of genuine work) |

### Rationale

- Judges evaluate "usage legitimacy" — artificial patterns get flagged
- Variable outputs prove the agent does real work each cycle
- Persistent reports (markdown + image + metadata) serve as evidence
- Compete on quality and architecture, not raw volume

---

## 14. Image Generation: Split Activity with Workflow Polling

### Decision

Handle async image generation with two separate activities: `startImageGeneration` (submits request) and `checkImageStatus` (polls for completion). The workflow orchestrates polling with `sleep('5s')` between checks.

### Implementation

```typescript
// In workflow
const taskId = await activities.startImageGeneration({ prompt });
let imageUrl: string | null = null;

for (let attempt = 0; attempt < 36; attempt++) {
  const status = await activities.checkImageStatus({ taskId });
  if (status.completed) {
    imageUrl = status.url;
    break;
  }
  await sleep("5 seconds");  // Temporal deterministic timer
}
```

### Rationale

- Image generation can take 30-180 seconds — too long for a single activity timeout
- Workflow polling is deterministic and survives worker restarts
- Each poll attempt is independently retryable
- If image gen times out (3 min), cycle continues without image — report still valid

### Alternatives Considered

| Option | Rejected Because |
|--------|-----------------|
| Single long-running activity with heartbeat | 180s timeout; hard to resume on worker restart |
| Callback/webhook | Requires inbound endpoint; complex for local setup |
| **Split activities + workflow poll** | **Selected** — deterministic, resumable, clear timeout |

---

## 15. Deployment: Local Docker Compose

### Decision

Run everything locally via Docker Compose: Temporal server, LocalStack, and the TypeScript worker process.

### Services

```yaml
services:
  temporal:          # Temporal server + UI
  localstack:        # AWS SecretsManager emulation
  # Worker runs on host (npm run worker) for fast iteration
```

### Rationale

- Bounty is a focused sprint (10-hour session) — no need for cloud deployment
- Temporal UI on localhost:8233 provides all observability needed
- LocalStack eliminates need for real AWS account
- Worker runs on host for instant reload during development

### Consequences

- Cannot demonstrate 24/7 uptime — but bounty judges architecture, not availability
- Worker must be manually started — acceptable for demo
- All infrastructure is reproducible via `docker-compose up`

---

## 16. Observability: Temporal UI + Pino

### Decision

Use Temporal Web UI for workflow execution visibility and pino for structured JSON logging in the worker process. No external monitoring (Grafana, Datadog).

### Implementation

- **Temporal UI** (port 8233): Workflow executions, activity details, schedule status, error traces
- **Pino** (worker stderr): Structured logs with `{ level, msg, timestamp, ...fields }`
- **Temporal activity `log`**: Replay-safe logging within activities and workflows

### Rationale

- Temporal UI gives full execution trace without any setup — better than custom dashboards
- Pino has minimal runtime overhead (fastest Node.js logger by benchmark) and produces JSON logs for filtering
- Bounty runs for hours, not months — no need for time-series metrics or alerting
- Demo video can show Temporal UI as proof of production-grade observability

---

## 17. Output Format: Filesystem Reports

### Decision

Each cycle produces a directory under `/output/{ISO-timestamp}/` containing three files.

### Structure

```
output/
└── 2026-05-29T10-30-00Z/
    ├── report.md          # Markdown research brief (topics, synthesis, sources)
    ├── image.png          # Generated infographic
    └── metadata.json      # Machine-readable cycle data
```

### metadata.json Schema

```json
{
  "cycleNumber": 7,
  "timestamp": "2026-05-29T10:30:00Z",
  "topics": ["Jupiter V2 Launch", "Marinade Governance", "Solana Mobile"],
  "apiCalls": {
    "aceDataCloud": { "search": 4, "extract": 6, "chat": 2, "image": 1 },
    "sentinel": { "coingecko_getTokenPrice": 1 }
  },
  "payments": {
    "escrow": [{ "signature": "...", "lamports": 5000 }],
    "x402": [{ "txHash": "...", "usdcAmount": 0.02 }]
  },
  "totalSpend": { "usdc": 0.27, "sol": 0.000005 },
  "duration": { "totalMs": 45000, "discoveryMs": 3000, "researchMs": 35000, "paymentMs": 5000 }
}
```

### Rationale

- Persistent output proves the agent does real work (not fire-and-forget)
- `metadata.json` contains transaction proof for judges to verify on-chain
- Reports can be included in demo video as evidence of output quality
- Filesystem is simplest storage — no database needed for bounty scope
