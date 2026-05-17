# SolScout — Feature Document

All functional features extracted from PROBLEM_STATEMENT.md, DECISIONS.md, ADR.md, and SPEC.md. Each feature is cross-referenced to its implementing issue(s).

---

## Feature Matrix

### F1: Agent Registration on SAP

| Attribute | Detail |
|-----------|--------|
| Source | DECISIONS 4.1, 4.2, 4.4; ADR 7 |
| Description | One-time registration of "SolScout" agent on SAP mainnet. Publishes `solscout:research_report` tool for Explorer visibility. Creates capability index (`solscout:research`) and protocol index (`solscout`). |
| Inputs | Agent name, tool definition (input/output schema), wallet keypair |
| Outputs | On-chain agent registration, tool published on SAP Explorer, indices created |
| Issue(s) | **SS-19** (registration workflow + activities), **SS-6** (SAP adapter) |

---

### F2: Escrow Creation

| Attribute | Detail |
|-----------|--------|
| Source | DECISIONS 5.1; ADR 6 |
| Description | Create pre-funded escrow account against Synapse Sentinel wallet. Parameters: 5,000 lamports/call, 1,000 max calls, 0.05 SOL deposit, 30-day expiry. |
| Inputs | Sentinel wallet address, escrow params, SOL deposit |
| Outputs | Escrow account PDA on-chain |
| Issue(s) | **SS-19** (creates escrow during registration), **SS-6** (escrow adapter) |

---

### F3: Scheduling (30-Minute Autonomous Loop)

| Attribute | Detail |
|-----------|--------|
| Source | DECISIONS 2.1, 2.2; ADR 3 |
| Description | Temporal Schedule triggers OrchestratorWorkflow every 30 minutes. Overlap policy: SKIP. Jitter: ±5 minutes. Can be paused/resumed programmatically. |
| Inputs | Schedule interval, overlap policy, jitter config |
| Outputs | Schedule visible in Temporal UI, triggers workflow on cadence |
| Issue(s) | **SS-20** (schedule client + CLI) |

---

### F4: Pre-Flight Balance Check

| Attribute | Detail |
|-----------|--------|
| Source | DECISIONS 5.3; ADR 4, 12 |
| Description | Before each cycle, check SOL and Base USDC/ETH balances. Graceful degradation: skip expensive services if below threshold, abort if critically low, pause schedule if both wallets empty. |
| Inputs | Wallet addresses, threshold config |
| Outputs | Go/degrade/abort decision |
| Issue(s) | **SS-18** (orchestrator pre-flight), **SS-9** (wallet adapter for balance checks) |

---

### F5: Dynamic Tool Discovery

| Attribute | Detail |
|-----------|--------|
| Source | DECISIONS 4.3; ADR 8 |
| Description | Every cycle, query SAP network for available tools by category (data, analytics). Verify Sentinel agent (`Ccr2yK3hLALU4p8oNRqrh4dGuvPJTth5KCLMio8cE1ph`) is active and reachable. Retrieve current pricing. Pass tool manifest to downstream workflows. |
| Inputs | Tool categories, Sentinel wallet address |
| Outputs | `DiscoveryResult` (tools list, sentinel status, pricing) |
| Issue(s) | **SS-14** (discovery workflow + activities), **SS-6** (SAP adapter) |

---

### F6: Trending Topic Search

| Attribute | Detail |
|-----------|--------|
| Source | DECISIONS 3.2, B; ADR 5, 9 |
| Description | Search "Solana DeFi trending news" via Ace Data Cloud `search.google`. Returns raw search results for topic selection. |
| Inputs | Search query string |
| Outputs | Array of search results (title, URL, snippet) |
| Issue(s) | **SS-15** (research workflow), **SS-7** (AceData search adapter) |

---

### F7: LLM Topic Selection

| Attribute | Detail |
|-----------|--------|
| Source | DECISIONS 3.2, 3.3; ADR 5, 9 |
| Description | Feed search results to gpt-4o-mini via Ace Data Cloud `openai.chat.completions`. LLM selects top 3 topics. Enforces 24-hour no-repeat window from `recentTopics` list. |
| Inputs | Search results, recent topics (last 24h), model: gpt-4o-mini |
| Outputs | 3 selected topics with reasoning |
| Issue(s) | **SS-15** (research workflow), **SS-7** (AceData LLM adapter), **SS-12** (topic-selection domain service) |

---

### F8: Deep Search Per Topic

| Attribute | Detail |
|-----------|--------|
| Source | DECISIONS 3.2; ADR 5 |
| Description | For each of the 3 selected topics, perform a focused search via `search.google` to find detailed sources. |
| Inputs | 3 topic queries |
| Outputs | Detailed search results per topic (URLs, snippets) |
| Issue(s) | **SS-15** (research workflow), **SS-7** (AceData search adapter) |

---

### F9: Content Extraction

| Attribute | Detail |
|-----------|--------|
| Source | DECISIONS 3.2; ADR 5 |
| Description | Extract structured content from top 2 URLs per topic (6 total) using `webextrator.extract`. Returns clean text/structured data from web pages. |
| Inputs | 6 URLs |
| Outputs | Extracted content per URL (title, text, metadata) |
| Issue(s) | **SS-15** (research workflow), **SS-7** (AceData extraction adapter) |

---

### F10: Research Synthesis

| Attribute | Detail |
|-----------|--------|
| Source | DECISIONS 3.2, 3.3; ADR 5 |
| Description | Feed all extracted content + topic context to gpt-4o via `openai.chat.completions`. Produces a structured research brief covering all 3 topics with analysis and sources cited. |
| Inputs | Extracted content from 6 URLs, topic metadata, model: gpt-4o |
| Outputs | Markdown research report |
| Issue(s) | **SS-15** (research workflow), **SS-7** (AceData LLM adapter) |

---

### F11: Infographic Generation

| Attribute | Detail |
|-----------|--------|
| Source | DECISIONS 3.5; ADR 14 |
| Description | Generate visual infographic from synthesis using `images.generate`. Async: startImageGen returns task ID, workflow polls checkImageStatus with `sleep("5 seconds")` between checks. Max 36 attempts (3 min timeout). If timeout, cycle continues without image. |
| Inputs | Prompt derived from synthesis |
| Outputs | Image URL (or null on timeout) |
| Issue(s) | **SS-15** (research workflow polling logic), **SS-7** (AceData image adapter) |

---

### F12: Sentinel Price Enrichment

| Attribute | Detail |
|-----------|--------|
| Source | DECISIONS 5.6; ADR 8 |
| Description | 1-2 calls per cycle to Synapse Sentinel: `coingecko_getTokenPrice` every cycle + `pyth_getPrice` alternating. Price data feeds into synthesis for market context. |
| Inputs | Token symbol / Pyth feed ID |
| Outputs | Real-time price data (price, timestamp, source) |
| Issue(s) | **SS-15** (research workflow), **SS-8** (Sentinel adapter), **SS-12** (variation service for rotation) |

---

### F13: Escrow Settlement (Solana)

| Attribute | Detail |
|-----------|--------|
| Source | DECISIONS 5.1, 5.2; ADR 6 |
| Description | After Sentinel tool invocations, settle the escrow via `settleCallsV2`. Generates on-chain transaction proof. Non-retryable on INSUFFICIENT_BALANCE or ESCROW_EXPIRED. |
| Inputs | Escrow PDA, number of calls to settle |
| Outputs | Transaction signature(s) |
| Issue(s) | **SS-16** (payment workflow), **SS-6** (SAP escrow adapter) |

---

### F14: x402 Payment (Base)

| Attribute | Detail |
|-----------|--------|
| Source | DECISIONS 3.4, 5.2; ADR 6 |
| Description | Ace Data Cloud SDK handles x402 payments inline via `createX402PaymentHandler()` with EIP-1193 adapter wrapping ethers Wallet. Each API call triggers an automatic USDC micropayment on Base. ~$0.02 per call. |
| Inputs | EVM private key (via EIP-1193 adapter), USDC balance on Base |
| Outputs | x402 transaction hashes (logged per call) |
| Issue(s) | **SS-7** (AceData client with x402 handler), **SS-9** (EVM wallet adapter) |

---

### F15: Spend Tracking and Budget Caps

| Attribute | Detail |
|-----------|--------|
| Source | DECISIONS 5.4; ADR 12, 13 |
| Description | Track cumulative spend per day. Daily caps: $2/day USDC (if hitting paid tier), 0.02 SOL/day. `shouldAbort` if balance below thresholds. Pure function — no external calls. |
| Inputs | Spend records, balance, cap config |
| Outputs | DailySpend summary, within-budget boolean, abort flag |
| Issue(s) | **SS-12** (spend-tracking domain service), **SS-18** (orchestrator uses it for pre-flight) |

---

### F16: Volume Variation (Anti-Pattern Detection)

| Attribute | Detail |
|-----------|--------|
| Source | DECISIONS 5.5; ADR 13 |
| Description | Built-in mechanisms to ensure organic transaction patterns: variable call count (9-15/cycle), schedule jitter (±5 min), topic rotation (24h window), Sentinel tool rotation (coingecko/pyth alternating). |
| Inputs | Cycle number, recent topics |
| Outputs | Call count for this cycle, jitter delay, Sentinel tool to use |
| Issue(s) | **SS-12** (variation domain service), **SS-20** (schedule jitter) |

---

### F17: Filesystem Report Output

| Attribute | Detail |
|-----------|--------|
| Source | DECISIONS A; ADR 17 |
| Description | Each cycle writes to `/output/{ISO-timestamp}/`: `report.md` (research brief), `image.png` (infographic), `metadata.json` (tx hashes, costs, topics, duration, API call counts). |
| Inputs | Research report, image data, cycle metadata |
| Outputs | Directory with 3 files on local filesystem |
| Issue(s) | **SS-17** (reporting workflow + activities), **SS-7** infrastructure (filesystem adapter in SPEC) |

---

### F18: Orchestrator Workflow Sequencing

| Attribute | Detail |
|-----------|--------|
| Source | DECISIONS 2.5, 2.6; ADR 2, 4 |
| Description | Parent workflow sequences: pre-flight → discovery → research → payment → reporting. Fail-forward: discovery/research fail → abort, payment fail → flag critical, reporting fail → log and continue. Passes `recentTopics` to prevent repeats. |
| Inputs | CycleInput (cycleNumber, recentTopics) |
| Outputs | CycleResult (success/failure, metadata) |
| Issue(s) | **SS-18** (orchestrator workflow) |

---

### F19: Secret Management (Key Loading)

| Attribute | Detail |
|-----------|--------|
| Source | DECISIONS 6.1; ADR 10 |
| Description | Worker startup fetches Solana keypair + EVM key from LocalStack SecretsManager. Keys held in memory only — never on disk after initial seeding. Init script (`setup-wallet.ts`) generates and seeds keys on docker-compose up. |
| Inputs | LocalStack endpoint, secret names |
| Outputs | Solana keypair (Uint8Array), EVM private key (string) |
| Issue(s) | **SS-4** (config + secrets adapter), **SS-2** (Docker Compose + setup script) |

---

### F20: Configuration Validation

| Attribute | Detail |
|-----------|--------|
| Source | SPEC SS-4; ADR 10 |
| Description | Zod-validated config loaded from environment variables. Fails fast on missing/invalid values. Covers: Temporal connection, RPC URLs, secret names, budget caps, thresholds. |
| Inputs | Environment variables |
| Outputs | Typed, validated config object |
| Issue(s) | **SS-4** (configuration and secrets management) |

---

### F21: Temporal Worker Lifecycle

| Attribute | Detail |
|-----------|--------|
| Source | SPEC SS-5; ADR 1 |
| Description | Worker connects to Temporal server, registers workflows + activities (with injected infrastructure adapters), and runs until terminated. Appears as registered worker in Temporal UI. |
| Inputs | Temporal connection config, workflow/activity registrations |
| Outputs | Running worker process, visible in Temporal UI |
| Issue(s) | **SS-5** (Temporal worker and client infrastructure) |

---

### F22: Structured Logging

| Attribute | Detail |
|-----------|--------|
| Source | DECISIONS 7.2; ADR 16 |
| Description | Pino structured JSON logging in worker. Fields: level, msg, timestamp, cycleNumber, workflow, activity. Temporal activity-level `log` for replay-safe logging within workflows. |
| Inputs | Log events from worker/activities |
| Outputs | JSON logs to stdout/stderr |
| Issue(s) | **SS-1** (pino dependency in scaffold), **SS-5** (worker logging setup) |

---

---

## Cross-Reference: Issues → Features

| Issue | Features Covered |
|-------|-----------------|
| SS-1  | F20 (partial: deps), F22 (pino dep) |
| SS-2  | F19 (LocalStack + setup-wallet) |
| SS-3  | — (CI quality gates, not a functional feature) |
| SS-4  | F19 (secrets adapter), F20 (config validation) |
| SS-5  | F21 (worker lifecycle), F22 (logging setup) |
| SS-6  | F1 (registration adapter), F2 (escrow creation), F5 (discovery adapter), F13 (escrow settlement) |
| SS-7  | F6 (search), F7 (LLM), F8 (deep search), F9 (extraction), F10 (synthesis), F11 (image gen), F14 (x402 client) |
| SS-8  | F12 (Sentinel adapter) |
| SS-9  | F4 (balance check), F14 (EVM wallet for x402) |
| SS-10 | F6-F12 (domain model types used by all research/discovery/payment) |
| SS-11 | F5-F17 (port interfaces for all outbound adapters) |
| SS-12 | F7 (topic selection logic), F15 (spend tracking), F16 (variation/jitter) |
| SS-13 | F4, F13, F15 (domain error types for abort/non-retryable) |
| SS-14 | F5 (discovery workflow) |
| SS-15 | F6, F7, F8, F9, F10, F11, F12 (full research pipeline) |
| SS-16 | F13 (escrow settlement), F14 (x402 recording) |
| SS-17 | F17 (report output) |
| SS-18 | F4 (pre-flight), F15 (budget check), F18 (orchestration sequencing) |
| SS-19 | F1 (registration), F2 (escrow creation) |
| SS-20 | F3 (schedule), F16 (jitter on schedule) |

---

## Cross-Reference: Features → Issues (Coverage Check)

| Feature | Covered By | Status |
|---------|-----------|--------|
| F1: Agent Registration | SS-6, SS-19 | Covered |
| F2: Escrow Creation | SS-6, SS-19 | Covered |
| F3: Scheduling | SS-20 | Covered |
| F4: Pre-Flight Balance Check | SS-9, SS-18 | Covered |
| F5: Dynamic Tool Discovery | SS-6, SS-14 | Covered |
| F6: Trending Topic Search | SS-7, SS-15 | Covered |
| F7: LLM Topic Selection | SS-7, SS-12, SS-15 | Covered |
| F8: Deep Search Per Topic | SS-7, SS-15 | Covered |
| F9: Content Extraction | SS-7, SS-15 | Covered |
| F10: Research Synthesis | SS-7, SS-15 | Covered |
| F11: Infographic Generation | SS-7, SS-15 | Covered |
| F12: Sentinel Price Enrichment | SS-8, SS-12, SS-15 | Covered |
| F13: Escrow Settlement | SS-6, SS-16 | Covered |
| F14: x402 Payment | SS-7, SS-9 | Covered |
| F15: Spend Tracking | SS-12, SS-18 | Covered |
| F16: Volume Variation | SS-12, SS-20 | Covered |
| F17: Filesystem Report Output | SS-17 | Covered |
| F18: Orchestrator Sequencing | SS-18 | Covered |
| F19: Secret Management | SS-2, SS-4 | Covered |
| F20: Configuration Validation | SS-4 | Covered |
| F21: Temporal Worker Lifecycle | SS-5 | Covered |
| F22: Structured Logging | SS-1, SS-5 | Covered |

---

## Gap Analysis

All 22 functional features are covered by at least one issue. No gaps found.

### Bounty Qualification Checklist → Feature Mapping

| Bounty Requirement | Feature(s) | Verified |
|--------------------|-----------|----------|
| Agent registered on SAP mainnet | F1 | Yes |
| Complete automated workflow runs end-to-end | F3, F18 | Yes |
| Escrow payments via Synapse RPC | F2, F13 | Yes |
| At least one AI capability in workflow | F6-F11 (4 services) | Yes |
| Synapse Sentinel used at least once | F12 | Yes |
| Ace Data Cloud account created | Prerequisite (manual) | N/A |
| x402 with AceDataCloud facilitator via Synapse RPC | F14 | Yes |
| 3+ distinct Ace Data Cloud services used | F6 (search), F9 (extract), F7+F10 (chat), F11 (image) = 4 | Yes |

### Competitive Differentiators → Feature Mapping

| Differentiator | Feature(s) | Verified |
|---------------|-----------|----------|
| Temporal orchestration | F3, F18, F21 | Yes |
| Meaningful research output | F17, F10, F11 | Yes |
| Legitimate usage patterns | F16, F7 (topic rotation) | Yes |
| Clean architecture | Hexagonal in SPEC.md | Yes |
| Published tool on SAP Explorer | F1 (published tool) | Yes |
