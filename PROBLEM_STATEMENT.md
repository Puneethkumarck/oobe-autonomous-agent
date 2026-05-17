# SolScout — Problem Statement

## Context

The Solana DeFi ecosystem moves fast. New token launches, protocol upgrades, governance proposals, and market shifts happen daily across dozens of platforms. Staying informed requires manually scanning Twitter, Discord, news aggregators, and on-chain data — a time-consuming process that most participants do poorly or skip entirely.

Meanwhile, the infrastructure for autonomous AI agents is maturing. OOBE Protocol's Synapse Agent Protocol (SAP) enables agents to register on-chain, discover tools, and settle micropayments without human intervention. Ace Data Cloud provides 83+ AI services via a unified API with pay-per-use x402 payment support.

The missing piece: a production-grade autonomous agent that leverages this infrastructure to deliver real value — not a toy demo, but a system that runs end-to-end without human input.

## Problem

Solana DeFi participants lack an automated way to:
1. Discover what's trending across the ecosystem in real-time
2. Extract structured insights from scattered sources
3. Receive synthesized research briefs without manual effort
4. Get price-enriched context alongside qualitative analysis

Current alternatives:
- **Manual research:** 1-2 hours daily scanning sources. Doesn't scale.
- **Newsletter/alerts:** Delayed, curated by others' priorities, not personalized.
- **Existing bots:** Simple price alerts or copy-paste news. No synthesis or analysis.

## Solution

**SolScout** is an autonomous on-chain research agent that:

1. **Discovers tools** via Synapse Agent Protocol — queries the SAP network each cycle to find available AI services and data sources
2. **Researches trends** using Ace Data Cloud — searches for trending topics, extracts content from sources, synthesizes findings using LLMs, generates visual summaries
3. **Enriches with live data** via Synapse Sentinel — fetches real-time token prices from CoinGecko/Pyth oracles to ground research in current market state
4. **Settles payments autonomously** — pays for every service consumed via on-chain escrow (Solana) and x402 protocol (Base), with no human approval step

The complete cycle (trigger → discover → research → pay → report) runs every 30 minutes without manual input.

## Architecture

```
Temporal Schedule (every 30 min)
    │
    ▼
┌─────────────────────────────────┐
│      OrchestratorWorkflow       │
├─────────────────────────────────┤
│                                 │
│  1. DiscoveryWorkflow           │
│     └── Query SAP for tools     │
│     └── Verify Sentinel active  │
│                                 │
│  2. ResearchWorkflow            │
│     └── Search trending topics  │
│     └── LLM selects top 3      │
│     └── Deep search per topic   │
│     └── Extract from URLs       │
│     └── Synthesize report       │
│     └── Generate infographic    │
│                                 │
│  3. PaymentWorkflow             │
│     └── Settle escrow (Sentinel)│
│     └── x402 payments (AceDC)   │
│                                 │
│  4. ReportingWorkflow           │
│     └── Write report.md         │
│     └── Save image + metadata   │
│                                 │
└─────────────────────────────────┘
```

## Technical Stack

| Component | Technology | Purpose |
|-----------|-----------|---------|
| Orchestration | Temporal (TypeScript SDK) | Durable workflow execution, scheduling, retries |
| Agent Protocol | SAP SDK (`@oobe-protocol-labs/synapse-sap-sdk`) | Registration, tool discovery, escrow payments |
| AI Services | Ace Data Cloud SDK (`@acedatacloud/sdk`) | Search, extraction, chat, image generation |
| On-chain Payments | x402 Client (`@acedatacloud/x402-client`) | Pay-per-request via USDC on Base |
| Solana RPC | Synapse RPC (free tier) | Transaction submission, escrow settlement |
| Price Data | Synapse Sentinel | CoinGecko/Pyth price feeds via SAP escrow |
| Secrets | AWS KMS/SecretsManager (LocalStack) | Wallet key management |
| Logging | Pino | Structured JSON logging |

## Workflow Per Cycle

### Step 1: Discovery
- Query SAP network for tools in categories: data, search, analytics
- Verify Synapse Sentinel agent is active and reachable
- Retrieve current pricing for discovered tools
- Pass tool manifest to downstream workflows

### Step 2: Research (13 API calls)
1. **Trending search** (1 call) — Search "Solana DeFi trending news"
2. **Topic selection** (1 call) — gpt-4o-mini picks top 3 topics from results
3. **Deep search** (3 calls) — One search per topic for detailed results
4. **Extraction** (6 calls) — Extract structured content from top 2 URLs per topic
5. **Synthesis** (1 call) — gpt-4o synthesizes all extracted data into a research brief
6. **Visualization** (1 call) — Generate infographic summarizing findings

### Step 3: Payment
- Settle Sentinel escrow (1-2 calls: `coingecko_getTokenPrice`, alternating `pyth_getPrice`)
- x402 payments already handled inline by Ace Data Cloud SDK during Step 2

### Step 4: Reporting
- Write markdown research report to filesystem
- Save generated infographic image
- Write metadata.json with tx hashes, costs, topics, timestamps

## Payment Architecture

Two separate payment rails running in parallel:

### On-chain Escrow (Solana) — General Payment Volume category
- Pre-funded escrow against Synapse Sentinel wallet
- 5,000 lamports per call, 1,000 max calls, 30-day expiry
- Settlement happens after each Sentinel tool invocation
- Generates verifiable on-chain transaction history

### x402 Protocol (Base) — Ace Data Cloud Usage category
- Pay-per-request USDC transfers on Base L2
- Ace Data Cloud facilitator verifies payment, executes AI service
- Each of the 12 Ace Data Cloud calls per cycle generates an x402 payment
- ~$0.02 per call, ~$0.27 per cycle total

## Constraints

| Constraint | Value | Rationale |
|-----------|-------|-----------|
| Budget (Ace Data Cloud) | Free tier (credits on registration) | Rely on free credits; $5 USDC backup on Base if needed |
| Budget (Solana) | 0.15 SOL | Covers registration + escrow + gas (no free option for on-chain SOL) |
| Synapse RPC | Free tier | Execution layer is free (10 RPS, 1M RPM, 1 tx/sec) |
| Daily spend cap | $2/day USDC (only if paid), 0.02 SOL/day | Prevents bugs from draining wallet |
| Cycle interval | 30 min (±5 min jitter) | If free tier holds, can run continuously; balances volume vs legitimacy |
| Workflow timeout | 10 minutes | Fail fast, next schedule fires fresh |
| Topic repeat window | 24 hours | Ensures genuine variation |
| Calls per cycle | 9-15 (variable) | Avoids artificial uniformity |

## Success Criteria

### Qualification (minimum bar)
- [ ] Agent registered on SAP mainnet
- [ ] Complete automated workflow runs end-to-end
- [ ] Escrow payments via Synapse RPC (free tier)
- [ ] At least one AI capability in workflow
- [ ] Synapse Sentinel used at least once
- [ ] Ace Data Cloud account created
- [ ] x402 with AceDataCloud facilitator via Synapse RPC
- [ ] 3+ distinct Ace Data Cloud services used (we use 4)

### Competitive differentiation
- [ ] Temporal orchestration (unique among submissions)
- [ ] Meaningful research output (not discarded responses)
- [ ] Legitimate usage patterns (topic variation, contextual calls)
- [ ] Clean architecture (decomposed workflows, typed activities)
- [ ] Professional demo video (narrated, shows full cycle)
- [ ] Published tool on SAP Explorer

## Risks

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|-----------|
| SDK incompatibility/bugs | Medium | High | Start integration early (May 17), test on devnet |
| Ace Data Cloud API instability | Low | Medium | Retries + fallback to fewer calls per cycle |
| Budget insufficient for competitive volume | Medium | Medium | Compete on quality, top up if needed |
| Mainnet registration fails | Low | High | Test registration flow on devnet first |
| Image gen too slow (>180s) | Low | Low | Timeout + skip, report still generated without image |
| Judges flag pattern as artificial | Low | High | Built-in variation, persistent output, metadata proves legitimacy |

## Timeline

| Date | Milestone |
|------|-----------|
| May 17-25 | Build: scaffolding, Temporal setup, SDK integration, devnet testing |
| May 26-28 | Fund wallets, register on mainnet, test with real payments |
| May 29-Jun 1 | Main bounty run (generate volume, ~20 cycles) |
| Jun 2-3 | Record demo video, write X post |
| Jun 4-5 | Submit on Superteam |
| Jun 10 | Winners announced |

## Bounty Context

- **Organizers:** OOBE Protocol × Ace Data Cloud (via Superteam)
- **Prize pool:** $2,400 total ($700/$500 per category, two categories)
- **Categories targeted:** Both (General Payment Volume + Ace Data Cloud Usage)
- **Competitors:** 13+ submissions at time of planning
- **Evaluation:** Volume (quantitative) + transaction patterns + agent behavior + usage legitimacy (qualitative)
