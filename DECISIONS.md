# SolScout — Design Decisions

All decisions resolved during the grill-me session (2026-05-16/17).

## Branch 1: Agent Purpose & Narrative

| # | Decision | Resolution |
|---|----------|-----------|
| 1.1 | What problem does this agent solve? | Research & Insight Agent — monitors Solana DeFi trends, extracts data, synthesizes findings into reports, generates visual summaries |
| 1.2 | Who is the target user? | Solana DeFi participants who need real-time ecosystem intelligence |
| 1.3 | Demo narrative + agent name? | "SolScout" — narrated screen recording (Loom/OBS), 2-3 min. Structure: registration → trigger → discovery → research → payment → output |
| 1.4 | Consumer or provider? | Consumer-first with one published tool (`solscout:research_report`) for Explorer discoverability. Not served live. |

## Branch 2: Temporal Workflow Architecture

| # | Decision | Resolution |
|---|----------|-----------|
| 2.1 | What triggers the loop? | Temporal Schedule — each cycle is an independent workflow execution |
| 2.2 | Loop frequency? | 30-minute intervals, tunable to 15 min for volume boost |
| 2.3 | continueAsNew strategy? | Not needed — each scheduled run is a fresh workflow with bounded history (resolved by 2.1) |
| 2.4 | Activity timeout + retry? | Tiered: fast (60s/3 retries), slow (180s/2 retries), payment (60s/5 retries, non-retryable on insufficient funds). Workflow timeout: 10 min |
| 2.5 | One workflow or multiple? | Fully decomposed: OrchestratorWorkflow → DiscoveryWorkflow, ResearchWorkflow, PaymentWorkflow, ReportingWorkflow + AgentRegistrationWorkflow (one-time, manual) |
| 2.6 | Failure handling? | Fail-forward: discovery fail → abort, research fail → abort, payment fail → flag critical (no blind retry), reporting fail → log and move on |

## Branch 3: AI Service Strategy (Ace Data Cloud)

| # | Decision | Resolution |
|---|----------|-----------|
| 3.1 | Which 3+ services? | 4 services: Web Search, Web Extraction, Chat Completions, Image Generation |
| 3.2 | Service chaining? | Pipeline: topic search → LLM selects 3 → deep search per topic → extract 2 URLs each → synthesize → generate image. 13 calls/cycle |
| 3.3 | Which LLM models? | gpt-4o-mini for topic selection, gpt-4o for synthesis |
| 3.4 | x402 network? | Base (EVM/USDC) for Ace Data Cloud. Solana for SAP/escrow. Two wallets. |
| 3.5 | Async service handling? | Split: startImageGen activity returns task ID, workflow polls via checkImageStatus activity with sleep('5s') between checks |

## Branch 4: SAP Integration & Tool Discovery

| # | Decision | Resolution |
|---|----------|-----------|
| 4.1 | How many agents? | Single agent "SolScout" — one wallet, concentrated volume |
| 4.2 | Capabilities/tools to publish? | Capability: `solscout:research`, `solscout:report`. Tool: `solscout:research_report` with input `{ topics, depth }` / output `{ report, image_url, sources }`. Published for visibility only. |
| 4.3 | Tool discovery in loop? | Real dynamic discovery each cycle — query SAP for available tools by category, verify Sentinel active, get pricing. Feeds into ResearchWorkflow. |
| 4.4 | Indexing strategy? | Full indexing: capability index (`solscout:research`) + protocol index (`solscout`). One-time during registration. |

## Branch 5: Payment Architecture

| # | Decision | Resolution |
|---|----------|-----------|
| 5.1 | Escrow params? | Sentinel escrow: 5,000 lamports/call, 1,000 max calls, 0.05 SOL deposit, 30-day expiry. Tool: `coingecko_getTokenPrice` |
| 5.2 | Escrow vs x402 usage? | Clean separation: escrow for SAP/Sentinel (Solana), x402 for Ace Data Cloud (Base). Both run every cycle. |
| 5.3 | Insufficient funds handling? | Pre-flight balance check at orchestrator start. Graceful degradation: skip services below threshold, abort if critically low, pause schedule if both wallets empty. |
| 5.4 | Budget cap / spending limits? | Primary: rely on free tiers (Synapse RPC free tier + Ace Data Cloud free credits). Backup: $5 USDC on Base if free credits don't cover x402. Solana: 0.15 SOL (no free option for escrow). Daily cap: $2/day USDC (only if hitting paid tier), 0.02 SOL/day. |
| 5.5 | Maximize volume legitimately? | Topic rotation (no repeats within 24h), variable call count (9-15/cycle), schedule jitter (±5 min), output persistence, provider rotation. |
| 5.6 | Sentinel integration? | 1-2 calls/cycle: `coingecko_getTokenPrice` every cycle + `pyth_getPrice` alternating. Price data feeds into synthesis. |

## Branch 6: Wallet & Security

| # | Decision | Resolution |
|---|----------|-----------|
| 6.1 | Private key management? | AWS KMS/SecretsManager via LocalStack. Init script seeds keys on docker-compose up. Keys fetched + decrypted at worker startup, held in memory only. |
| 6.2 | Initial funding? | Primary: free tiers (Synapse RPC + Ace Data Cloud credits). Solana: 0.15 SOL (escrow + registration + gas). Backup: $5 USDC + $0.50 ETH on Base only if free credits insufficient. Actual cost discovered during dev/testing phase. |
| 6.3 | Drain protection? | Lightweight: pre-flight balance check + daily cap. Small budget is its own protection. |
| 6.4 | Wallet architecture? | Single wallet per chain: 1 Solana keypair + 1 EVM key, both in LocalStack. |

## Branch 7: Deployment & Operations

| # | Decision | Resolution |
|---|----------|-----------|
| 7.1 | Where to run? | Local machine (Docker Compose: Temporal + LocalStack + Worker). Focused 10-hour session. |
| 7.2 | Monitoring? | Temporal UI (localhost:8233) + pino structured logging to console/file. No external alerting. |
| 7.3 | Timeline? | Build by May 28, mainnet run May 29-Jun 1, demo recording Jun 2-3, submit by Jun 5. Winners Jun 10. |

## Branch 8: Submission & Demo

| # | Decision | Resolution |
|---|----------|-----------|
| 8.1 | Demo format? | Narrated screen recording (Loom/OBS), 2-3 min, single take during live run. |
| 8.2 | Competitive edge? | Architecture quality + legitimate agent behavior + meaningful output. Temporal orchestration differentiates from simple scripts. Compete on quality, not volume. |

## Cleanup Decisions

| # | Decision | Resolution |
|---|----------|-----------|
| A | Output format? | Filesystem: `/output/{timestamp}/report.md` + `image.png` + `metadata.json` (tx hashes, costs, services). |
| B | Topic selection? | Search-first: search trending topics → LLM picks top 3 → deep research. Truly autonomous, grounded in real-time data. |
| C | Wallet funding mechanics? | Solana: 0.15 SOL via exchange to generated keypair. Base: only if free credits don't cover x402 — $5 USDC + $0.50 ETH via Coinbase (native Base withdrawal). Discover actual need during testing. |

## Summary

- **Agent:** SolScout — autonomous Solana DeFi research agent
- **Stack:** TypeScript, Temporal, SAP SDK, Ace Data Cloud SDK, Solana Web3.js, ethers.js
- **Architecture:** Fully decomposed Temporal workflows (orchestrator + 4 child workflows)
- **Services:** 4 Ace Data Cloud (search, extract, chat, image) + Sentinel (price data)
- **Payments:** x402 on Base (Ace Data Cloud) + escrow on Solana (Sentinel)
- **Budget:** Primarily free tiers (Synapse RPC + Ace Data Cloud credits). 0.15 SOL for Solana escrow/registration. $5 USDC backup on Base if needed.
- **Runtime:** If free credits hold — unlimited cycles within free tier limits. If paid — 10-hour focused session, ~20 cycles.
- **Differentiator:** Production-grade architecture, legitimate research output, quality over volume
- **Deadline:** Submit by Jun 5, winners Jun 10
