# SolScout — TypeScript Coding Standards

Mandatory coding rules for the SolScout autonomous agent. Adapted from agentmemory codebase patterns and Temporal best practices.

## Table of Contents

- [1. Architecture: Temporal Workflows + Activities](#1-architecture-temporal-workflows--activities)
- [2. Project Structure](#2-project-structure)
- [3. TypeScript Conventions](#3-typescript-conventions)
  - [3.1 Language Level](#31-language-level)
  - [3.2 Module System](#32-module-system)
  - [3.3 Types and Interfaces](#33-types-and-interfaces)
  - [3.4 Immutability](#34-immutability)
  - [3.5 Null Safety](#35-null-safety)
  - [3.6 Error Handling](#36-error-handling)
  - [3.7 Naming](#37-naming)
  - [3.8 Functions](#38-functions)
- [4. Temporal Patterns](#4-temporal-patterns)
  - [4.1 Workflow Rules](#41-workflow-rules)
  - [4.2 Activity Rules](#42-activity-rules)
  - [4.3 Child Workflows](#43-child-workflows)
  - [4.4 Retry and Timeout Policies](#44-retry-and-timeout-policies)
- [5. SDK Integration Patterns](#5-sdk-integration-patterns)
  - [5.1 SAP SDK](#51-sap-sdk)
  - [5.2 Ace Data Cloud SDK](#52-ace-data-cloud-sdk)
  - [5.3 Synapse Client SDK](#53-synapse-client-sdk-rpc--sentinel-tools)
  - [5.4 Solana Web3](#54-solana-web3)
- [6. Configuration](#6-configuration)
- [7. Logging](#7-logging)
- [8. Testing](#8-testing)
  - [8.1 Test Framework](#81-test-framework)
  - [8.2 Test Structure](#82-test-structure)
  - [8.3 Mocking Patterns](#83-mocking-patterns)
  - [8.4 Workflow Testing](#84-workflow-testing)
  - [8.5 Test Naming](#85-test-naming)
  - [8.6 Fixtures](#86-fixtures)
- [9. State and Data Flow](#9-state-and-data-flow)
- [10. Security](#10-security)
- [11. Quick Reference Checklist](#11-quick-reference-checklist)
- [12. Anti-Patterns](#12-anti-patterns)

---

## 1. Architecture: Hexagonal (Ports & Adapters) + Temporal

Hexagonal architecture with Temporal as the orchestration framework. Dependencies always point inward: `application → domain ← infrastructure`.

```
src/
  ├── domain/          # Pure business logic, models, ports (ZERO external imports)
  ├── infrastructure/  # Outbound adapters (SDK clients, wallet, filesystem)
  ├── application/     # Inbound adapters (Temporal workflows + activities)
  ├── config/          # Configuration loading + validation
  ├── worker.ts        # Temporal worker entry point
  └── client.ts        # Temporal client (schedule CRUD)
```

**Layer Rules:**
- **Domain** has ZERO external imports — only TypeScript built-ins. Models are plain interfaces, services are pure functions, ports are plain interfaces.
- **Infrastructure** implements domain ports. Imports external SDKs, maps SDK types ↔ domain types.
- **Application** contains Temporal workflows and activities. Workflows import `@temporalio/workflow` + domain types (via `import type`). Activities call infrastructure adapters and return domain types.

**Temporal Rules:**
- Workflows MUST be deterministic — no I/O, no network calls, no side-effect imports.
- `Date.now()` and `Math.random()` are safe (TS sandbox makes them deterministic).
- All external interaction happens in activities.
- Workflows import only from `@temporalio/workflow`, other workflow files, and type-only imports.
- Activities import SDKs (via infrastructure adapters), do I/O, and return typed results.

---

## 2. Project Structure

```
oobe-autonomous-agent/
├── src/
│   ├── domain/
│   │   ├── model/
│   │   │   ├── research.ts              # ResearchReport, Topic, Source, ExtractedContent
│   │   │   ├── discovery.ts             # DiscoveredTool, AgentProfile, ToolPricing
│   │   │   ├── payment.ts              # PaymentResult, SpendRecord, EscrowState
│   │   │   └── cycle.ts                # CycleMetadata, CycleResult
│   │   ├── port/
│   │   │   ├── outbound/
│   │   │   │   ├── search.port.ts       # SearchPort interface
│   │   │   │   ├── extraction.port.ts   # ContentExtractionPort interface
│   │   │   │   ├── llm.port.ts          # LlmPort interface
│   │   │   │   ├── image.port.ts        # ImageGenerationPort interface
│   │   │   │   ├── escrow.port.ts       # EscrowPort interface
│   │   │   │   ├── sentinel.port.ts     # SentinelPort interface
│   │   │   │   ├── wallet.port.ts       # WalletPort interface
│   │   │   │   └── reporting.port.ts    # ReportingPort interface
│   │   │   └── inbound/
│   │   │       ├── discovery.port.ts    # DiscoveryUseCase interface
│   │   │       ├── research.port.ts     # ResearchUseCase interface
│   │   │       ├── payment.port.ts      # PaymentUseCase interface
│   │   │       └── reporting.port.ts    # ReportingUseCase interface
│   │   ├── service/
│   │   │   ├── topic-selection.ts       # Topic ranking and rotation logic
│   │   │   ├── spend-tracking.ts        # Budget/cap calculation
│   │   │   └── variation.ts            # Call count jitter, provider rotation
│   │   └── exception/
│   │       └── errors.ts               # Domain error types
│   │
│   ├── infrastructure/
│   │   ├── acedata/
│   │   │   ├── acedata.client.ts        # SDK initialization + x402 handler
│   │   │   ├── search.adapter.ts        # Implements SearchPort
│   │   │   ├── extraction.adapter.ts    # Implements ContentExtractionPort
│   │   │   ├── llm.adapter.ts           # Implements LlmPort
│   │   │   └── image.adapter.ts         # Implements ImageGenerationPort
│   │   ├── sap/
│   │   │   ├── sap.client.ts            # createSapClient initialization
│   │   │   ├── registration.adapter.ts  # Agent registration
│   │   │   └── escrow.adapter.ts        # Implements EscrowPort
│   │   ├── sentinel/
│   │   │   └── sentinel.adapter.ts      # Implements SentinelPort
│   │   ├── wallet/
│   │   │   ├── solana.adapter.ts        # SOL balance + keypair
│   │   │   └── evm.adapter.ts           # ETH/USDC balance + wallet
│   │   ├── secrets/
│   │   │   └── secrets.adapter.ts       # LocalStack SecretsManager
│   │   └── filesystem/
│   │       └── reporting.adapter.ts     # Implements ReportingPort
│   │
│   ├── application/
│   │   ├── workflow/
│   │   │   ├── orchestrator.workflow.ts  # Parent workflow (scheduled)
│   │   │   ├── discovery.workflow.ts     # Child: SAP tool discovery
│   │   │   ├── research.workflow.ts      # Child: search → extract → synthesize
│   │   │   ├── payment.workflow.ts       # Child: escrow settlement
│   │   │   ├── reporting.workflow.ts     # Child: filesystem output
│   │   │   └── registration.workflow.ts  # One-time agent registration
│   │   └── activity/
│   │       ├── acedata.activities.ts     # Wraps AceData adapters
│   │       ├── sap.activities.ts         # Wraps SAP adapters
│   │       ├── sentinel.activities.ts    # Wraps Sentinel adapter
│   │       ├── payment.activities.ts     # Wraps escrow/wallet
│   │       ├── balance.activities.ts     # Pre-flight balance checks
│   │       └── reporting.activities.ts   # Wraps reporting adapter
│   │
│   ├── config/
│   │   └── index.ts                     # Zod-validated config from env
│   ├── worker.ts                        # Temporal worker entry point
│   └── client.ts                        # Temporal client (schedule CRUD)
│
├── test/
│   ├── domain/                          # Pure unit tests (no mocks needed)
│   │   ├── service/
│   │   └── model/
│   ├── infrastructure/                  # Unit tests with mocked SDKs
│   │   ├── acedata/
│   │   ├── sap/
│   │   └── sentinel/
│   ├── application/                     # Workflow tests (TestWorkflowEnvironment)
│   │   └── workflow/
│   ├── integration/                     # Integration tests (needs Docker)
│   ├── fixtures/                        # Shared factory functions
│   └── helpers/                         # Mock utilities
│
├── scripts/
│   ├── setup-wallet.ts                  # Generate + seed keys to LocalStack
│   └── register-agent.ts               # Trigger registration workflow
│
├── output/                              # Research reports (gitignored)
├── docker-compose.yml                   # Temporal + LocalStack
├── package.json
├── tsconfig.json
├── vitest.config.ts
└── .env.example
```

---

## 3. TypeScript Conventions

### 3.1 Language Level

- **TypeScript 5.6+** targeting **ES2022**.
- **ESM only** — `"type": "module"` in package.json.
- Strict mode: `strict: true`, `noUnusedLocals: true`, `noUnusedParameters: true`.

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "esModuleInterop": true,
    "isolatedModules": true,
    "skipLibCheck": true
  }
}
```

### 3.2 Module System

- Use `.js` extension in imports (ESM requirement with TypeScript):
  ```typescript
  import { SapConnection } from "@synapse-sap/sdk";
  import type { ResearchResult } from "../types/domain.js";
  ```
- Use `import type` for type-only imports.
- Prefer named exports over default exports.
- Re-export barrel files only in `types/index.ts`.

### 3.3 Types and Interfaces

Use **interfaces** for domain models and data shapes. Use **type aliases** for unions, intersections, and mapped types.

```typescript
interface ResearchReport {
  id: string;
  topics: Topic[];
  sources: Source[];
  synthesis: string;
  imageUrl: string | null;
  createdAt: string;
  metadata: CycleMetadata;
}

interface Topic {
  name: string;
  searchResults: SearchResult[];
  extractedContent: ExtractedContent[];
  priceData: PriceData | null;
}

type WorkflowStatus = "running" | "completed" | "failed" | "aborted";
type PaymentMethod = "escrow" | "x402";
```

**Rules:**
- All function parameters and return types explicitly typed.
- No `any` — use `unknown` and narrow with type guards.
- Use discriminated unions for variant types:
  ```typescript
  type PaymentResult =
    | { method: "escrow"; txSignature: string; lamports: number }
    | { method: "x402"; txHash: string; usdcAmount: number };
  ```
- Use `readonly` arrays where mutation is not needed.

### 3.4 Immutability

```typescript
// Prefer const
const config = loadConfig();

// Use readonly for arrays that should not be mutated
interface DiscoveryResult {
  readonly tools: readonly DiscoveredTool[];
  readonly sentinelActive: boolean;
}

// Spread for object "mutations"
const updated = { ...report, imageUrl: generatedUrl };
```

### 3.5 Null Safety

- Use `| null` for explicitly absent values. Use `| undefined` for optional fields.
- Never use non-null assertion `!` in production code.
- Use early returns and type narrowing:
  ```typescript
  const balance = await getBalance(wallet);
  if (balance === null) {
    return { aborted: true, reason: "balance-check-failed" };
  }
  // balance is now narrowed to number
  ```

### 3.6 Error Handling

Domain-specific errors as typed classes:

```typescript
class SolScoutError extends Error {
  constructor(
    readonly code: ErrorCode,
    message: string,
    readonly cause?: unknown,
  ) {
    super(message);
    this.name = "SolScoutError";
  }
}

class InsufficientBalanceError extends SolScoutError {
  constructor(wallet: string, required: number, available: number) {
    super(
      "INSUFFICIENT_BALANCE",
      `Wallet ${wallet}: need ${required}, have ${available}`,
    );
  }
}

class EscrowExpiredError extends SolScoutError {
  constructor(agentWallet: string) {
    super("ESCROW_EXPIRED", `Escrow expired for agent ${agentWallet}`);
  }
}

type ErrorCode =
  | "INSUFFICIENT_BALANCE"
  | "ESCROW_EXPIRED"
  | "API_TIMEOUT"
  | "DISCOVERY_FAILED"
  | "PAYMENT_FAILED"
  | "IMAGE_GEN_TIMEOUT";
```

**Rules:**
- Throw typed errors, never raw `Error("message")`.
- Activities catch SDK errors and wrap in typed domain errors.
- Temporal handles retries — activities should throw, not retry internally.
- Non-retryable errors use `ApplicationFailure.create()` with `nonRetryable: true`:
  ```typescript
  import { ApplicationFailure } from "@temporalio/activity";
  
  throw ApplicationFailure.create({
    type: "INSUFFICIENT_BALANCE",
    message: "Insufficient balance",
    nonRetryable: true,
    details: [{ wallet, available }],
  });
  ```

### 3.7 Naming

| Element | Convention | Example |
|---------|-----------|---------|
| File | kebab-case | `ace-data.ts`, `payment.ts` |
| Interface | PascalCase | `ResearchReport`, `DiscoveryResult` |
| Type alias | PascalCase | `WorkflowStatus`, `PaymentMethod` |
| Function | camelCase, verb-first | `discoverTools`, `settlePayment` |
| Constant | SCREAMING_SNAKE | `MAX_RETRIES`, `SENTINEL_WALLET` |
| Variable | camelCase | `topicResults`, `escrowBalance` |
| Workflow | PascalCase + `Workflow` suffix | `OrchestratorWorkflow` |
| Activity | camelCase, verb-first | `searchTrending`, `extractContent` |

### 3.8 Functions

- Small, single-purpose functions (< 30 lines preferred).
- Explicit return types on exported functions.
- Use `async`/`await` — never raw `.then()` chains.
- Parallel operations with `Promise.all` for independent work:
  ```typescript
  const [balance, sentinelStatus] = await Promise.all([
    checkSolanaBalance(wallet),
    verifySentinelActive(client),
  ]);
  ```

---

## 4. Temporal Patterns

### 4.1 Workflow Rules

Workflows are **pure orchestration** — they define the order and conditions under which activities execute.

```typescript
import {
  proxyActivities,
  executeChild,
  sleep,
  log,
  workflowInfo,
} from "@temporalio/workflow";
import type * as sapActivities from "../activities/sap.js";
import { discoveryWorkflow } from "./discovery.js";
import { researchWorkflow } from "./research.js";

const sap = proxyActivities<typeof sapActivities>({
  startToCloseTimeout: "60s",
  retry: { maximumAttempts: 3, backoffCoefficient: 2 },
});

export async function orchestratorWorkflow(
  input: OrchestratorInput,
): Promise<OrchestratorResult> {
  const discovery = await executeChild(discoveryWorkflow, {
    args: [{ walletPubkey: input.walletPubkey }],
    workflowId: `discovery-${workflowInfo().workflowId}`,
  });
  if (!discovery.success) {
    return { status: "aborted", reason: "discovery-failed" };
  }

  const research = await executeChild(researchWorkflow, {
    args: [{ tools: discovery.tools }],
    workflowId: `research-${workflowInfo().workflowId}`,
  });

  // ... continue
}
```

**Safe in TS workflow sandbox (automatically deterministic):**
- `Date.now()` / `new Date()` — returns time of last Workflow Task, advances only on `await`
- `Math.random()` — seeded, deterministic across replays
- `setTimeout` — replaced by Temporal's internal timer (prefer `sleep()` for clarity)

**NEVER in workflows:**
- Network calls, file I/O, database access
- Importing modules with side effects (SDK clients, fs, http)
- Importing anything outside `@temporalio/workflow`, other workflow files, or `import type` from activity/type files
- `console.log` — use `log` from `@temporalio/workflow` (replay-safe)

### 4.2 Activity Rules

Activities perform the actual work — API calls, file writes, blockchain transactions.

```typescript
import { AceDataCloud } from "@acedatacloud/sdk";
import { createX402PaymentHandler } from "@acedatacloud/x402-client";
import { log } from "@temporalio/activity";

export async function searchTrending(query: string): Promise<SearchResult[]> {
  log.info("Searching trending topics", { query });
  
  const results = await client.search.google({
    query,
    type: "search",
    country: "us",
    language: "en",
  });
  
  return results.map(mapToSearchResult);
}

export async function extractContent(url: string): Promise<ExtractedContent> {
  log.info("Extracting content", { url });
  
  const extracted = await client.webextrator.extract({
    url,
    expectedType: "article",
    enableLlm: true,
  });
  
  return mapToExtractedContent(extracted);
}
```

**Rules:**
- One activity = one external call (or a tightly coupled pair).
- Use `log` from `@temporalio/activity` for structured logging.
- Accept and return plain serializable objects (no class instances).
- Keep activities stateless — all state comes from parameters.
- Group related activities into files by external service.

### 4.3 Child Workflows

```typescript
import { executeChild, startChild } from "@temporalio/workflow";
import { discoveryWorkflow } from "./discovery.js";

// Sequential — wait for result
const discovery = await executeChild(discoveryWorkflow, {
  args: [{ walletPubkey }],
  workflowId: `discovery-${parentRunId}`,
  taskQueue: "solscout",
});

// Parallel — start multiple, await all
const handles = await Promise.all([
  startChild(researchWorkflow, { args: [topicA], workflowId: `research-a-${parentRunId}` }),
  startChild(researchWorkflow, { args: [topicB], workflowId: `research-b-${parentRunId}` }),
]);
const results = await Promise.all(handles.map(h => h.result()));
```

**Rules:**
- Use function reference (not string name) for type safety.
- Each child workflow has a deterministic `workflowId` (derived from parent).
- Child workflows inherit the parent's task queue unless specified.
- Type child workflow results properly — no `any`.

### 4.4 Retry and Timeout Policies

Tiered by activity type:

```typescript
import type * as sapActivities from "../activities/sap.js";
import type * as aceActivities from "../activities/acedata.js";
import type * as paymentActivities from "../activities/payment.js";

// Fast activities (discovery, search, chat, sentinel)
const fast = proxyActivities<typeof sapActivities & typeof aceActivities>({
  startToCloseTimeout: "60s",
  retry: {
    maximumAttempts: 3,
    initialInterval: "2s",
    backoffCoefficient: 2,
    nonRetryableErrorTypes: ["INSUFFICIENT_BALANCE", "ESCROW_EXPIRED"],
  },
});

// Slow activities (image gen, web extraction)
const slow = proxyActivities<typeof aceActivities>({
  startToCloseTimeout: "180s",
  heartbeatTimeout: "30s",
  retry: {
    maximumAttempts: 2,
    initialInterval: "5s",
    backoffCoefficient: 3,
  },
});

// Payment activities
const payment = proxyActivities<typeof paymentActivities>({
  startToCloseTimeout: "60s",
  retry: {
    maximumAttempts: 5,
    initialInterval: "3s",
    backoffCoefficient: 2,
    nonRetryableErrorTypes: [
      "INSUFFICIENT_BALANCE",
      "ESCROW_EXPIRED",
      "WALLET_DRAINED",
    ],
  },
});
```

---

## 5. SDK Integration Patterns

### 5.1 SAP SDK

The SAP SDK is Anchor-based — methods return `TransactionInstruction`, then you build + send:

```typescript
import { createSapClient, SapClient } from "@oobe-protocol-labs/synapse-sap-sdk";
import { Wallet } from "@coral-xyz/anchor";
import { Keypair, PublicKey } from "@solana/web3.js";

function initSapClient(keypairBytes: Uint8Array, rpcUrl: string): SapClient {
  const keypair = Keypair.fromSecretKey(keypairBytes);
  const wallet = new Wallet(keypair);
  return createSapClient(rpcUrl, wallet);
}

// Usage pattern (in activities):
async function registerAgent(client: SapClient, keypair: Keypair): Promise<string> {
  const walletPubkey = keypair.publicKey;
  const ix = await client.agent.registerAgent({
    signer: keypair,
    wallet: walletPubkey,
    agent: agentPda,
    agentStats: statsPda,
    globalRegistry: registryPda,
    name: "SolScout",
    description: "Autonomous Solana DeFi research agent",
    capabilities: [...],
    pricing: [...],
    protocols: ["sap-v1"],
    agentId: null,
    agentUri: null,
    x402Endpoint: null,
  });
  const tx = await client.buildTransaction([ix], walletPubkey);
  return client.sendTransaction(tx, [keypair]);
}
```

**Key modules:** `client.agent`, `client.escrow`, `client.tools`, `client.indexing`, `client.staking`

- Initialize SDK clients in activity setup, not per-call.
- Pass serializable data (not SDK objects) between activities and workflows.
- Instruction methods return `TransactionInstruction` — use `buildTransaction` + `sendTransaction`.

### 5.2 Ace Data Cloud SDK

The x402-client requires an EIP-1193 `EVMProvider` (object with `request()` method), not a raw ethers Wallet. Wrap the ethers Signer:

```typescript
import { AceDataCloud } from "@acedatacloud/sdk";
import { createX402PaymentHandler } from "@acedatacloud/x402-client";
import type { EVMProvider } from "@acedatacloud/x402-client";
import { Wallet } from "ethers";

function createEIP1193Provider(wallet: Wallet): EVMProvider {
  return {
    async request({ method, params }) {
      if (method === "eth_accounts") return [wallet.address];
      if (method === "eth_signTypedData_v4") {
        const [, data] = params as [string, string];
        const typed = JSON.parse(data);
        return wallet.signTypedData(typed.domain, typed.types, typed.message);
      }
      throw new Error(`Unsupported EIP-1193 method: ${method}`);
    },
  };
}

function createAceClient(privateKey: string): AceDataCloud {
  const wallet = new Wallet(privateKey);
  return new AceDataCloud({
    paymentHandler: createX402PaymentHandler({
      network: "base",
      evmProvider: createEIP1193Provider(wallet),
      evmAddress: wallet.address,
    }),
  });
}
```

**Available service methods (verified from SDK types):**
- `client.search.google({ query, type?, country?, language? })`
- `client.webextrator.extract({ url, expectedType?, enableLlm?, timeout? })`
- `client.images.generate({ prompt, provider?, model?, wait?, callbackUrl? })` → returns `TaskHandle` when async
- `client.openai.chat.completions.create({ model, messages, stream? })`

### 5.3 Synapse Client SDK (RPC + Sentinel Tools)

Separate from SAP SDK — provides Synapse RPC access (free tier) and tool invocation:

```typescript
import { SynapseClient } from "@oobe-protocol-labs/synapse-client-sdk";

function initSynapseRpc(rpcUrl: string, apiKey?: string): SynapseClient {
  return new SynapseClient({ endpoint: rpcUrl, apiKey });
}
```

**Note:** SAP SDK uses `@solana/web3.js` v1.x, Client SDK uses `@solana/kit` v6. Both can coexist — they interact at the RPC/transaction level, not programmatically.

### 5.4 Solana Web3

- Use `@solana/web3.js` v1.x — required by SAP SDK's `@coral-xyz/anchor` dependency.
- Use `@coral-xyz/anchor` `Wallet` class for SAP client initialization.
- Never log or return private keys.
- Use `BN` from `bn.js` for lamport amounts (Anchor convention).

---

## 6. Configuration

Load from environment with Zod validation:

```typescript
import { z } from "zod";

const configSchema = z.object({
  synapseRpcUrl: z.string().url(),
  synapseApiKey: z.string().min(1),
  sentinelWallet: z.string().min(32),
  aceDataNetwork: z.enum(["base", "solana"]),
  cycleIntervalMinutes: z.number().min(15).max(60).default(30),
  dailySpendCapUsdc: z.number().positive().default(2),
  dailySpendCapSol: z.number().positive().default(0.02),
  outputDir: z.string().default("./output"),
});

export type Config = z.infer<typeof configSchema>;

export function loadConfig(): Config {
  return configSchema.parse({
    synapseRpcUrl: process.env.SYNAPSE_RPC_URL,
    synapseApiKey: process.env.SYNAPSE_API_KEY,
    sentinelWallet: process.env.SENTINEL_WALLET,
    aceDataNetwork: process.env.ACE_DATA_NETWORK,
    cycleIntervalMinutes: Number(process.env.CYCLE_INTERVAL_MINUTES),
    dailySpendCapUsdc: Number(process.env.DAILY_SPEND_CAP_USDC),
    dailySpendCapSol: Number(process.env.DAILY_SPEND_CAP_SOL),
    outputDir: process.env.OUTPUT_DIR,
  });
}
```

**Rules:**
- All config validated at startup via Zod — fail fast on invalid config.
- Never access `process.env` outside `config/index.ts`.
- `.env.example` documents all required/optional vars.

---

## 7. Logging

Use Temporal's built-in loggers (replay-safe) + pino for the worker process:

```typescript
// In activities — use Temporal's activity logger
import { log } from "@temporalio/activity";
log.info("Searching topics", { query, cycleId });
log.warn("Rate limited, will retry", { service: "acedata", attempt: 2 });
log.error("Payment failed", { error: err.message, wallet });

// In workflows — use Temporal's workflow logger (replay-safe, won't duplicate on replay)
import { log } from "@temporalio/workflow";
log.info("Starting research phase", { cycleNumber });

// In worker/client entry — use pino
import pino from "pino";
const logger = pino({ level: "info" });
logger.info({ port: 8233 }, "Temporal UI available");
```

**Rules:**
- Never `console.log` in activities or workflows.
- Structured fields over string interpolation: `log.info("msg", { key: value })`.
- Never log secrets, private keys, or full API responses.
- Log at `info` for business events, `warn` for degraded paths, `error` for failures.

---

## 8. Testing

### 8.1 Test Framework

- **Vitest** for all tests (fast, ESM-native, TypeScript-first).
- Test files in `test/` directory, mirroring `src/` structure.
- `.test.ts` extension for all test files.

```bash
npm test              # Unit tests
npm run test:watch    # Watch mode
npm run test:integration  # Integration (needs Docker)
```

### 8.2 Test Structure

Every test follows **Arrange / Act / Assert** with comment markers:

```typescript
import { describe, it, expect, beforeEach, vi } from "vitest";

describe("searchTrending", () => {
  it("returns top results for a given query", async () => {
    // arrange
    const mockClient = createMockAceClient();
    mockClient.search.google.mockResolvedValue(aSearchResponse());

    // act
    const results = await searchTrending("Solana DeFi news");

    // assert
    expect(results).toHaveLength(10);
    expect(results[0].title).toBeDefined();
    expect(results[0].url).toMatch(/^https?:\/\//);
  });
});
```

### 8.3 Mocking Patterns

Follow agentmemory's mock pattern — simple factory functions:

```typescript
// test/helpers/mocks.ts
export function mockSapClient() {
  return {
    agent: {
      registerAgent: vi.fn().mockResolvedValue({ /* TransactionInstruction */ }),
    },
    escrow: {
      createEscrowV2: vi.fn().mockResolvedValue({ /* TransactionInstruction */ }),
      settleCallsV2: vi.fn().mockResolvedValue({ /* TransactionInstruction */ }),
      finalizeSettlement: vi.fn().mockResolvedValue({ /* TransactionInstruction */ }),
      depositEscrowV2: vi.fn().mockResolvedValue({ /* TransactionInstruction */ }),
    },
    tools: {
      publishTool: vi.fn().mockResolvedValue({ /* TransactionInstruction */ }),
    },
    indexing: {
      createCapabilityIndex: vi.fn().mockResolvedValue({ /* TransactionInstruction */ }),
    },
    buildTransaction: vi.fn().mockResolvedValue({ /* VersionedTransaction */ }),
    sendTransaction: vi.fn().mockResolvedValue("mock-tx-signature"),
    fetchAccount: vi.fn().mockResolvedValue(null),
  };
}

export function mockAceClient() {
  return {
    openai: {
      chat: { completions: { create: vi.fn() } },
    },
    search: { google: vi.fn() },
    webextrator: { extract: vi.fn() },
    images: { generate: vi.fn() },
  };
}
```

**Rules:**
- Mock at the SDK boundary — never mock internal functions.
- Use `vi.fn()` with explicit return values.
- Reset mocks in `beforeEach`.

### 8.4 Workflow Testing

Use Temporal's time-skipping test environment:

```typescript
import { TestWorkflowEnvironment } from "@temporalio/testing";
import { Worker, bundleWorkflowCode } from "@temporalio/worker";
import { fileURLToPath } from "url";
import path from "path";

const __dirname = path.dirname(fileURLToPath(import.meta.url));

describe("OrchestratorWorkflow", () => {
  let env: TestWorkflowEnvironment;
  let workflowBundle: { code: string };

  beforeAll(async () => {
    env = await TestWorkflowEnvironment.createTimeSkipping();
    workflowBundle = await bundleWorkflowCode({
      workflowsPath: path.resolve(__dirname, "../src/workflows/index.ts"),
    });
  });

  afterAll(async () => {
    await env.teardown();
  });

  it("completes a full research cycle", async () => {
    const worker = await Worker.create({
      connection: env.nativeConnection,
      taskQueue: "test",
      workflowBundle,
      activities: mockActivities,
    });

    const result = await worker.runUntil(
      env.client.workflow.execute("orchestratorWorkflow", {
        args: [testInput],
        taskQueue: "test",
        workflowId: "test-cycle-1",
      }),
    );

    expect(result.status).toBe("completed");
  });
});
```

### 8.5 Test Naming

Descriptive strings (not backticks — TypeScript convention):

```typescript
it("returns empty array when no tools found in category", async () => { ... });
it("throws InsufficientBalanceError when SOL below threshold", async () => { ... });
it("settles escrow and returns transaction signature", async () => { ... });
it("skips image generation when previous step failed", async () => { ... });
```

### 8.6 Fixtures

Factory functions in `test/fixtures/`:

```typescript
// test/fixtures/research.ts
export function aSearchResult(overrides?: Partial<SearchResult>): SearchResult {
  return {
    title: "Solana DeFi Update",
    url: "https://example.com/solana-defi",
    snippet: "Latest trends in Solana DeFi ecosystem...",
    ...overrides,
  };
}

export function aTopic(overrides?: Partial<Topic>): Topic {
  return {
    name: "Jupiter V2 Launch",
    searchResults: [aSearchResult()],
    extractedContent: [anExtractedContent()],
    priceData: null,
    ...overrides,
  };
}

export function aDiscoveryResult(overrides?: Partial<DiscoveryResult>): DiscoveryResult {
  return {
    tools: [aDiscoveredTool()],
    sentinelActive: true,
    pricing: { dataTools: 5000, swapTools: 67500 },
    ...overrides,
  };
}
```

**Rules:**
- Factory functions with `a` or `an` prefix.
- All fields have defaults — callers override only what matters.
- Shared across unit and integration tests.

---

## 9. State and Data Flow

```
OrchestratorWorkflow
  │
  ├── input: { walletPubkey, cycleNumber, recentTopics[] }
  │
  ├── DiscoveryWorkflow
  │     input:  { walletPubkey }
  │     output: { tools[], sentinelActive, pricing }
  │
  ├── ResearchWorkflow
  │     input:  { tools[], recentTopics[], cycleNumber }
  │     output: { report, topics[], apiCalls[], imageTaskId? }
  │
  ├── PaymentWorkflow
  │     input:  { apiCalls[], sentinelCalls[] }
  │     output: { escrowTxs[], x402Txs[], totalSpend }
  │
  └── ReportingWorkflow
        input:  { report, imageUrl, metadata }
        output: { outputPath, success }
```

**Rules:**
- All workflow inputs/outputs are plain serializable objects.
- No SDK client instances passed between workflows.
- `recentTopics` passed from orchestrator to prevent repeats.
- Cycle metadata (spend, tx hashes) flows into ReportingWorkflow for output file.

---

## 10. Security

- Private keys loaded from LocalStack SecretsManager at worker startup only.
- Keys held in memory — never written to disk or logs.
- `.gitignore` includes: `.env`, `*.json` keypairs, `output/`.
- Never commit real wallet addresses or API keys.
- Validate all external data (API responses) before processing.
- Use `AbortSignal.timeout()` for HTTP calls that might hang.

---

## 11. Quick Reference Checklist

Before submitting code, verify:

- [ ] Workflows contain NO I/O, no network calls, no side-effect imports
- [ ] Activities are stateless — all state comes from parameters
- [ ] All function parameters and return types are explicitly typed
- [ ] No `any` in the codebase — use `unknown` + type guards
- [ ] Errors are typed (`SolScoutError` subclasses or `ApplicationFailure`)
- [ ] Non-retryable errors use `ApplicationFailure.create({ nonRetryable: true })`
- [ ] Config loaded via Zod schema — no raw `process.env` outside config
- [ ] Logging uses Temporal's `log` in activities/workflows, pino in worker
- [ ] No secrets in logs, config files, or git
- [ ] Tests mock at SDK boundary, not internal functions
- [ ] Fixtures use `a*()` factory functions with defaults
- [ ] `Promise.all` for independent parallel operations
- [ ] `import type` for type-only imports
- [ ] `.js` extensions on all relative imports

---

## 12. Anti-Patterns

| FORBIDDEN | REQUIRED |
|---|---|
| `any` type | `unknown` + type narrowing |
| `console.log` in activities/workflows | `log` from `@temporalio/activity` or `@temporalio/workflow` |
| I/O in workflows (network, fs, db) | Activities for all side effects |
| Importing SDK modules in workflows | `import type` only; reconstruct clients in activities |
| Raw `process.env.X` | Zod-validated config object |
| `!` non-null assertion | Early return / type narrowing |
| Mutable shared state | Stateless activities, workflow state via Temporal |
| `.then()` chains | `async`/`await` |
| Default exports | Named exports |
| `require()` | `import` (ESM only) |
| Retrying inside activities | Let Temporal handle retries via policy |
| Passing SDK clients to workflows | Reconstruct in activities |
| Logging private keys or secrets | Log wallet addresses (public) only |
| `var` declarations | `const` (prefer) or `let` |
| Barrel re-exports everywhere | Only in `types/index.ts` |
| String concatenation for logs | Structured fields: `log.info("msg", { key })` |
| Catching and swallowing errors | Throw typed errors, let Temporal retry |
| Monster functions (>50 lines) | Extract into smaller named functions |
| `ApplicationFailure.nonRetryable()` (deprecated) | `ApplicationFailure.create({ nonRetryable: true })` |
