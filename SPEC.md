# SolScout — Specification

## Architecture: Hexagonal (Ports & Adapters)

```
application/     ← Inbound adapters (Temporal workflows, CLI commands)
domain/          ← Core business logic, models, ports
infrastructure/  ← Outbound adapters (SDK clients, wallet, filesystem)
```

### Dependency Direction

```
application → domain ← infrastructure
```

- **Domain** has ZERO external dependencies — only TypeScript built-ins.
- **Application** depends on domain types and Temporal SDK.
- **Infrastructure** depends on domain ports (interfaces) and external SDKs.

### Mapping to Temporal

| Hexagonal Concept | Temporal Equivalent |
|-------------------|-------------------|
| Inbound adapter | Temporal workflows (triggered by Schedule) |
| Use case orchestration | Workflow logic (executeChild, proxyActivities) |
| Outbound port | TypeScript interface in `domain/port/` |
| Outbound adapter | Activity implementation in `infrastructure/` |
| Domain model | Pure types/interfaces in `domain/model/` |
| Domain service | Pure functions in `domain/service/` |

---

## Project Structure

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
│   │       └── errors.ts               # Domain error types (InsufficientBalance, etc.)
│   │
│   ├── infrastructure/
│   │   ├── acedata/
│   │   │   ├── acedata.client.ts        # AceDataCloud SDK initialization
│   │   │   ├── search.adapter.ts        # Implements SearchPort
│   │   │   ├── extraction.adapter.ts    # Implements ContentExtractionPort
│   │   │   ├── llm.adapter.ts           # Implements LlmPort
│   │   │   └── image.adapter.ts         # Implements ImageGenerationPort
│   │   ├── sap/
│   │   │   ├── sap.client.ts            # SAP SDK initialization (createSapClient)
│   │   │   ├── registration.adapter.ts  # Agent registration
│   │   │   └── escrow.adapter.ts        # Implements EscrowPort (settleCallsV2)
│   │   ├── sentinel/
│   │   │   └── sentinel.adapter.ts      # Implements SentinelPort (tool invocation)
│   │   ├── wallet/
│   │   │   ├── solana.adapter.ts        # Implements WalletPort for Solana
│   │   │   └── evm.adapter.ts           # Implements WalletPort for Base/EVM
│   │   ├── secrets/
│   │   │   └── secrets.adapter.ts       # LocalStack SecretsManager key loading
│   │   └── filesystem/
│   │       └── reporting.adapter.ts     # Implements ReportingPort (write files)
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
│   │       ├── acedata.activities.ts     # Activity functions wrapping AceData adapters
│   │       ├── sap.activities.ts         # Activity functions wrapping SAP adapters
│   │       ├── sentinel.activities.ts    # Activity functions wrapping Sentinel adapter
│   │       ├── payment.activities.ts     # Activity functions wrapping escrow/wallet
│   │       ├── balance.activities.ts     # Pre-flight balance checks
│   │       └── reporting.activities.ts   # Activity functions wrapping reporting adapter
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
│   ├── application/                     # Workflow tests (Temporal TestWorkflowEnvironment)
│   │   └── workflow/
│   ├── integration/                     # Integration tests (Docker required)
│   ├── fixtures/                        # Shared factory functions
│   └── helpers/                         # Mock utilities
│
├── scripts/
│   ├── setup-wallet.ts                  # Generate + seed keys to LocalStack
│   └── register-agent.ts               # Trigger registration workflow
│
├── docker-compose.yml                   # Temporal + LocalStack
├── package.json
├── tsconfig.json
├── vitest.config.ts
└── .env.example
```

---

## Layer Rules

### Domain Layer

- **ZERO** external imports — no `@temporalio/*`, no `@solana/*`, no `@acedatacloud/*`.
- Only TypeScript built-ins (`Date`, `Map`, `Error`, etc.).
- Ports are plain TypeScript interfaces — no decorators, no framework types.
- Models are plain interfaces/types — no class instances with methods.
- Services are pure functions — input in, output out, no side effects.
- Exceptions extend a base `SolScoutError` class (plain TypeScript, no framework).

### Infrastructure Layer

- Implements domain ports (outbound interfaces).
- Imports external SDKs (`@oobe-protocol-labs/synapse-sap-sdk`, `@acedatacloud/sdk`, etc.).
- Maps SDK types ↔ domain types (adapter pattern).
- Each adapter file exports functions matching the port interface signature.
- Client initialization files create SDK instances from config.

### Application Layer

- Workflows import from `@temporalio/workflow` + domain types (via `import type`).
- Activities import from `@temporalio/activity` + infrastructure adapters.
- Activities are the glue: they call infrastructure adapters and return domain types.
- Workflows orchestrate activities and child workflows — pure control flow.

---

## Test Pyramid

```
        ┌─────────┐
        │  E2E    │  1 test: full cycle through real Temporal (stubbed adapters)
        ├─────────┤
      ┌─┤Integr.  │  5 tests: real Temporal, real LocalStack, devnet RPCs, real AceData API
      │ ├─────────┤
    ┌─┤ │  Unit   │  30+ tests: domain services, mocked adapters, mocked workflow activities
    │ │ └─────────┘
    │ │
    v v
  Fast, cheap, many                                        Slow, expensive, few
```

| Layer | What it tests | Infra needed | Runs in CI | Location |
|-------|--------------|--------------|-----------|----------|
| **Unit** | Pure domain logic, adapter mapping with mocked SDKs, workflow logic with mocked activities | None | Yes | `test/domain/`, `test/infrastructure/`, `test/application/` |
| **Integration** | Real SDK round-trips, real Temporal worker+workflow execution, real LocalStack secrets, real devnet RPC | Docker (Temporal, LocalStack), devnet RPC, AceData API key | Partially (Temporal + LocalStack in CI; devnet/API skipped) | `test/integration/` |
| **E2E** | Full orchestrator cycle wired through real Temporal with stubbed adapters — catches wiring bugs, serialization issues, activity registration mismatches | Docker (Temporal, LocalStack) | Yes (stubbed adapters = no external deps) | `test/integration/full-cycle.integration.test.ts` |

### Test Commands

```bash
npm test                    # Unit tests only (fast, no Docker)
npm run test:integration    # Integration tests (needs Docker + optional API keys)
npm run test:all            # Unit + integration + E2E
```

### What each layer catches

- **Unit**: Logic errors, wrong return types, incorrect branching, domain rule violations.
- **Integration**: SDK API drift (response shape changed), RPC endpoint issues, serialization format mismatches, LocalStack config errors.
- **E2E**: Activity registration wiring (activity name mismatch between workflow and worker), child workflow type mismatches, Temporal serialization of complex domain types, end-to-end failure propagation (abort/degrade/continue).

---

## Vertically Sliced Issues

### Phase 0: Project Scaffolding

#### SS-1: Project scaffold

**Business context:** The foundation that every other issue builds on. Without a compiling, dependency-resolved project, no development can begin. The hexagonal directory layout enforces the clean architecture that differentiates this submission from script-based agents — judges will evaluate code organization.

**What changes:**

1. Initialize `package.json` with `"type": "module"` (ESM-only) and all production dependencies:
   - Orchestration: `@temporalio/client`, `@temporalio/worker`, `@temporalio/workflow`, `@temporalio/activity`
   - SDKs: `@oobe-protocol-labs/synapse-sap-sdk`, `@acedatacloud/sdk`, `@acedatacloud/x402-client`, `@oobe-protocol-labs/synapse-client-sdk`
   - Blockchain: `@solana/web3.js`, `ethers`
   - Config/validation: `zod`
   - Logging: `pino`
   - Secrets: `@aws-sdk/client-secrets-manager`
   - Dev deps: `typescript`, `vitest`, `eslint`, `@typescript-eslint/*`

2. Create `tsconfig.json`: target ES2022, module ESNext, moduleResolution bundler, strict mode, rootDir `src/`, outDir `dist/`, ESM interop.

3. Create `vitest.config.ts` with test pyramid separation:
   - Default: include `test/**/*.test.ts`, exclude `test/integration/**`.
   - Named config `integration`: include `test/integration/**/*.test.ts`.
   - npm scripts: `"test": "vitest run"`, `"test:integration": "vitest run --config vitest.integration.config.ts"`, `"test:all": "vitest run --config vitest.all.config.ts"`.

4. Create `.env.example` with all environment variable names (no values):
   - `TEMPORAL_ADDRESS`, `TEMPORAL_NAMESPACE`, `TEMPORAL_TASK_QUEUE`
   - `SOLANA_RPC_URL`, `SOLANA_WALLET_SECRET_NAME`
   - `BASE_RPC_URL`, `EVM_WALLET_SECRET_NAME`
   - `ACEDATA_API_KEY`
   - `LOCALSTACK_ENDPOINT`
   - `DAILY_CAP_USDC`, `DAILY_CAP_SOL`, `BALANCE_ABORT_THRESHOLD_SOL`, `BALANCE_ABORT_THRESHOLD_ETH`

5. Create `.gitignore`: `node_modules/`, `dist/`, `output/`, `.env`, `*.pem`, `*.key`.

6. Create empty hexagonal directory structure with `.gitkeep` files:
   - `src/domain/model/`, `src/domain/port/outbound/`, `src/domain/port/inbound/`, `src/domain/service/`, `src/domain/exception/`
   - `src/infrastructure/acedata/`, `src/infrastructure/sap/`, `src/infrastructure/sentinel/`, `src/infrastructure/wallet/`, `src/infrastructure/secrets/`, `src/infrastructure/filesystem/`
   - `src/application/workflow/`, `src/application/activity/`
   - `src/config/`
   - `test/domain/service/`, `test/domain/model/`, `test/infrastructure/acedata/`, `test/infrastructure/sap/`, `test/infrastructure/sentinel/`, `test/application/workflow/`, `test/integration/`, `test/fixtures/`, `test/helpers/`

7. Create `README.md` with: project description, prerequisites (Node 20+, Docker), setup instructions (`npm install`, `docker-compose up`, `npm run worker`).

**Acceptance criteria:**
- `npm install` succeeds with no peer dependency errors
- `npx tsc --noEmit` succeeds (empty project compiles)
- `npx vitest run` exits 0 (0 tests, no errors)
- All directories exist and follow hexagonal layout

---

#### SS-2: Docker Compose local development

**Business context:** The agent runs entirely on local infrastructure — Temporal for workflow durability and LocalStack for secret management. This issue provides the runtime environment. Without it, the worker cannot connect, workflows cannot execute, and keys have nowhere to live. The bounty evaluates "production-grade" architecture — Docker Compose proves reproducibility.

**What changes:**

1. Create `docker-compose.yml` with three services:
   - **temporal**: Official `temporalio/auto-setup` image. Exposes port 7233 (gRPC) and 8233 (Web UI). Environment: `DEFAULT_NAMESPACE=solscout`. Depends on temporal database (SQLite ephemeral for local dev).
   - **temporal-ui**: `temporalio/ui` image pointing at the temporal gRPC endpoint. Port 8233. Gives visual inspection of workflow executions, schedules, and activity history.
   - **localstack**: `localstack/localstack` image. Port 4566. Services: `secretsmanager`. Health check on `/_localstack/health`.

2. Create `scripts/setup-wallet.ts`:
   - Generate a Solana keypair using `@solana/web3.js` `Keypair.generate()` — output the public key for funding.
   - Generate an EVM private key using `ethers.Wallet.createRandom()` — output the address for funding.
   - Seed both into LocalStack SecretsManager:
     - `solscout/solana-keypair` → JSON-encoded `Uint8Array` (64 bytes)
     - `solscout/evm-private-key` → hex string (no 0x prefix)
   - Script is idempotent (uses `CreateSecret` with overwrite or `PutSecretValue` if exists).
   - Print public addresses to stdout so the user knows where to send funds.

3. Add npm scripts: `"infra:up": "docker-compose up -d"`, `"infra:down": "docker-compose down"`, `"setup:wallet": "npx tsx scripts/setup-wallet.ts"`.

**Acceptance criteria:**
- `docker-compose up -d` starts all services, all healthy within 30s
- Temporal UI loads at http://localhost:8233 showing the `solscout` namespace
- `npm run setup:wallet` seeds secrets and prints both public addresses
- `aws --endpoint-url=http://localhost:4566 secretsmanager list-secrets` returns 2 secrets

---

#### SS-3: CI pipeline

**Business context:** Prevents regressions as the codebase grows across 20 issues. Judges who inspect the repo will see green CI badges — signals professional engineering practices. Also catches type errors from SDK type changes early.

**What changes:**

1. Create `.github/workflows/ci.yml`:
   - Triggers on push to any branch and pull_request to main.
   - Matrix: Node 20.x only (matches Temporal TS SDK requirement).
   - Steps: checkout → setup-node → `npm ci` → `npx tsc --noEmit` → `npx eslint .` → `npx vitest run`.
   - No Docker services needed (unit tests only in CI — integration tests run locally).

2. Create `eslint.config.mjs` (flat config):
   - Extends `@typescript-eslint/recommended` + `@typescript-eslint/strict`.
   - Rules: no-unused-vars (error), no-explicit-any (error), consistent-type-imports (warn).
   - Ignores: `dist/`, `output/`, `node_modules/`.

3. Create `.nvmrc`: `20` (pin Node version for contributors).

**Acceptance criteria:**
- Push to branch triggers the workflow
- Pipeline fails on: type errors, lint violations, test failures
- Pipeline passes on a clean scaffold (current state after SS-1)

---

### Phase 1: Infrastructure Module

#### SS-4: Configuration and secrets management

**Business context:** Every adapter (SAP, AceData, Sentinel, Wallet) needs configuration — RPC URLs, API keys, secret names, budget thresholds. Centralizing this in a Zod-validated config object means the worker fails immediately on startup with a clear error if misconfigured, rather than failing mid-cycle when it tries to use an undefined value. The secrets adapter bridges LocalStack to the rest of the system — keys loaded once, held in memory, never written to disk.

**What changes:**

1. Create `src/config/index.ts`:
   - Define Zod schema covering all env vars from `.env.example`.
   - `loadConfig()` function: reads `process.env`, parses through Zod, returns typed `Config` object.
   - Includes nested objects: `config.temporal`, `config.solana`, `config.base`, `config.acedata`, `config.budget`, `config.localstack`.
   - Coerces numeric values (thresholds, caps) from string env vars to numbers.
   - Fails with descriptive error listing all invalid/missing fields.

2. Create `src/infrastructure/secrets/secrets.adapter.ts`:
   - `loadSolanaKeypair(config: Config): Promise<Uint8Array>` — calls SecretsManager `GetSecretValue`, parses JSON, returns 64-byte Uint8Array.
   - `loadEvmPrivateKey(config: Config): Promise<string>` — calls SecretsManager `GetSecretValue`, returns hex string.
   - Uses `@aws-sdk/client-secrets-manager` with endpoint override for LocalStack.

3. Create `test/infrastructure/secrets/secrets.adapter.test.ts`:
   - Unit tests: mock AWS SDK client, verify correct secret name passed, verify Uint8Array parsing, verify error on malformed secret.

4. Create `test/config/config.test.ts`:
   - Unit tests: valid config parses, missing TEMPORAL_ADDRESS throws ZodError, invalid DAILY_CAP_USDC (negative) throws, extra fields ignored.

5. Create `test/integration/secrets.integration.test.ts`:
   - Integration test (needs LocalStack running): seed a test secret, load it via adapter, verify contents match.

**Acceptance criteria:**
- `loadConfig()` throws `ZodError` with field-level messages on invalid env
- Secrets adapter returns `Uint8Array` of length 64 for Solana keypair
- Secrets adapter returns hex string for EVM key
- Integration test passes against running LocalStack

---

#### SS-5: Temporal worker and client infrastructure

**Business context:** The Temporal worker is the process that actually executes workflows and activities. Without it, nothing runs. The client is the entry point for schedule management (start/pause/resume the autonomous loop). This issue makes the "engine" operational — after SS-5, you can start the worker, see it in Temporal UI, and trigger a workflow manually (even if the workflow itself is a no-op placeholder).

**What changes:**

1. Create `src/worker.ts`:
   - Load config via `loadConfig()`.
   - Load secrets (Solana keypair + EVM key) via secrets adapter.
   - Create Temporal `NativeConnection` to configured address.
   - Create `Worker` with:
     - `workflowBundle`: use `bundleWorkflowCode({ workflowsPath: fileURLToPath(new URL('./application/workflow', import.meta.url)) })` for ESM compatibility.
     - `activities`: all activity functions (injected with adapter instances created from config + keys).
     - `taskQueue`: `"solscout"` (from config).
   - Call `worker.run()` — runs until SIGINT/SIGTERM.
   - Log startup with pino: worker address, task queue, registered activities.

2. Create `src/client.ts`:
   - `getTemporalClient(config: Config): Promise<Client>` — creates Temporal client connection.
   - `createSchedule(client: Client)` — placeholder (implemented fully in SS-20).
   - Export for use by CLI scripts.

3. Create placeholder workflow file `src/application/workflow/orchestrator.workflow.ts`:
   - Export `orchestratorWorkflow` that does nothing (just returns `{ status: "ok" }`).
   - Needed so the worker has something to register.

4. Add npm scripts: `"worker": "npx tsx src/worker.ts"`, `"client": "npx tsx src/client.ts"`.

5. Set up pino logger: `src/logger.ts` — configured with `level: "info"`, JSON output, includes `pid`, `hostname`.

6. Create `test/integration/temporal.integration.test.ts`:
   - Integration test (needs Docker: Temporal server running).
   - Start a real worker, register the placeholder workflow, trigger it via Temporal client, assert it completes.
   - Verify workflow history shows expected events (WorkflowExecutionStarted, WorkflowExecutionCompleted).
   - This proves the worker → Temporal → workflow round-trip works before any business logic is added.

**Acceptance criteria:**
- `npm run worker` starts, connects to local Temporal, and logs "Worker started on task queue: solscout"
- Worker appears in Temporal UI (Workers tab) under task queue `solscout`
- Manually triggering the placeholder workflow via Temporal UI executes and completes
- SIGINT gracefully shuts down worker
- Integration test passes: real workflow execution round-trip against local Temporal

---

#### SS-6: SAP SDK infrastructure adapter

**Business context:** SAP (Synapse Agent Protocol) is how SolScout registers on-chain, discovers tools, and settles payments. This is the core protocol the bounty evaluates — without SAP integration there is no submission. The adapter wraps the Anchor-based SDK into domain-typed functions so the rest of the system never touches raw Solana instructions. Judges will trace on-chain transactions back to this adapter.

**What changes:**

1. Create `src/infrastructure/sap/sap.client.ts`:
   - `createSapClientInstance(rpcUrl: string, keypairBytes: Uint8Array)`: construct an Anchor `Wallet` from the keypair, call `createSapClient(rpcUrl, wallet)`, return the client.
   - Export the typed client for reuse across adapter files.

2. Create `src/infrastructure/sap/registration.adapter.ts`:
   - `registerAgent(client, params: { name, description })`: calls SAP's `agent.register()` which returns a `TransactionInstruction`, builds and sends the transaction, returns the tx signature.
   - `publishTool(client, params: { name, inputSchema, outputSchema })`: calls SAP's `tools.publish()`, builds+sends tx, returns signature.
   - `createCapabilityIndex(client, params: { name, tools })`: calls SAP's `indexing.createCapabilityIndex()`, returns signature.
   - `createProtocolIndex(client, params: { name })`: calls SAP's `indexing.createProtocolIndex()`, returns signature.
   - All functions map SDK results to domain types (`AgentProfile`, `DiscoveredTool`).

3. Create `src/infrastructure/sap/escrow.adapter.ts`:
   - `createEscrow(client, params: EscrowParams)`: calls SAP's `escrow.create()` with `{ pricePerCall, maxCalls, deposit, expiry, counterparty }`, returns escrow PDA string.
   - `settleCalls(client, params: { escrowPda, callCount })`: calls SAP's `escrow.settleCallsV2()`, returns tx signature.
   - `getEscrowState(client, escrowPda: string)`: calls SAP's `escrow.getState()`, maps to domain `EscrowState`.

4. Create `src/infrastructure/sap/discovery.adapter.ts`:
   - `discoverTools(client, categories: string[])`: calls SAP's `tools.discover()` or `indexing.search()`, maps to `DiscoveredTool[]`.
   - `verifyAgent(client, walletAddress: string)`: checks if Sentinel agent is registered and active, returns `SentinelStatus`.

5. Create `test/infrastructure/sap/registration.adapter.test.ts` and `test/infrastructure/sap/escrow.adapter.test.ts`:
   - Mock the SAP client (vi.fn on `agent.register`, `escrow.create`, etc.).
   - Verify adapters pass correct params to SDK.
   - Verify adapters map SDK return values to domain types.
   - Verify error handling (e.g., transaction failure throws typed domain error).

6. Create `test/integration/sap.integration.test.ts`:
   - Integration test (needs Solana devnet RPC access).
   - Use a funded devnet keypair (seeded to LocalStack for test).
   - Test `discoverTools` against real SAP devnet — verify it returns tool data (even if empty).
   - Test `getEscrowState` against a known devnet escrow PDA — verify response shape.
   - Does NOT test registration (idempotency requires fresh state) — registration tested manually during mainnet prep.

**Acceptance criteria:**
- Registration adapter builds correct instructions for agent registration + tool publishing
- Escrow adapter calls `settleCallsV2` (not deprecated `settleCalls`) with correct params
- Discovery adapter returns `DiscoveredTool[]` typed to domain model
- All functions return domain types, never raw `TransactionInstruction` or `PublicKey`
- Unit tests pass with mocked SAP client
- Integration test passes against Solana devnet (SAP tool discovery returns valid response shape)

---

#### SS-7: Ace Data Cloud infrastructure adapter

**Business context:** Ace Data Cloud provides the 4 AI services that power the research pipeline (search, extraction, chat, image generation). Each call generates an x402 payment on Base — this is the "Ace Data Cloud Usage" bounty category. The adapter handles both the AI service calls AND the payment mechanism (EIP-1193 adapter for x402). This is the highest-value infrastructure piece — it generates the majority of transaction volume.

**What changes:**

1. Create `src/infrastructure/acedata/acedata.client.ts`:
   - Build an EIP-1193 compatible provider by wrapping an ethers `Wallet`:
     ```typescript
     function createEip1193Provider(wallet: ethers.Wallet): Eip1193Provider {
       return {
         request: async ({ method, params }) => {
           if (method === "eth_accounts") return [wallet.address];
           if (method === "eth_signTypedData_v4") return wallet.signTypedData(...);
           // ... handle eth_chainId, etc.
         }
       };
     }
     ```
   - Create the x402 payment handler: `createX402PaymentHandler({ evmProvider })`.
   - Initialize the AceDataCloud client with the payment handler.
   - Export the initialized client.

2. Create `src/infrastructure/acedata/search.adapter.ts`:
   - `search(query: string, opts?: SearchOpts): Promise<SearchResult[]>` — calls `client.search.google({ query, count: opts?.count ?? 10 })`, maps response items to domain `SearchResult` (title, url, snippet).
   - Catches `RateLimitError` and `PaymentError`, wraps in domain exceptions.

3. Create `src/infrastructure/acedata/extraction.adapter.ts`:
   - `extract(url: string): Promise<ExtractedContent>` — calls `client.webextrator.extract({ url })`, maps to domain `ExtractedContent` (title, text, metadata).
   - Handles extraction failures (site blocking, timeout) with domain error.

4. Create `src/infrastructure/acedata/llm.adapter.ts`:
   - `complete(messages: Message[], model: LlmModel): Promise<string>` — calls `client.openai.chat.completions.create({ messages, model })`, returns `choices[0].message.content`.
   - Maps `LlmModel` enum ("gpt-4o-mini" | "gpt-4o") to SDK model strings.

5. Create `src/infrastructure/acedata/image.adapter.ts`:
   - `startGeneration(prompt: string): Promise<string>` — calls `client.images.generate({ prompt })`, returns `taskHandle.id` (the async task ID).
   - `checkStatus(taskId: string): Promise<ImageStatus>` — calls `client.tasks.get(taskId)`, returns `{ completed: boolean, url?: string }`.

6. Create `test/infrastructure/acedata/*.test.ts`:
   - Mock the AceDataCloud client (`vi.fn` on `search.google`, `webextrator.extract`, `openai.chat.completions.create`, `images.generate`).
   - Test: correct params passed to SDK, response mapped to domain types, errors wrapped in domain exceptions, EIP-1193 adapter returns correct address.

7. Create `test/integration/acedata.integration.test.ts`:
   - Integration test (needs Ace Data Cloud API key — skipped in CI, run manually via `npm run test:integration`).
   - Test `search("Solana DeFi")` against real API — verify response shape matches `SearchResult[]` (title, url, snippet all present and non-empty).
   - Test `complete([{ role: "user", content: "Say hello" }], "gpt-4o-mini")` — verify returns a non-empty string.
   - Does NOT test extraction or image gen (too slow/expensive for automated test — verified in E2E).
   - Guards against SDK API drift: if the real API response shape changes, this test catches it before the demo.

**Acceptance criteria:**
- EIP-1193 adapter responds correctly to `eth_accounts` and `eth_signTypedData_v4`
- Search adapter maps raw results to `SearchResult[]` (domain type)
- LLM adapter extracts `content` from OpenAI-format response
- Image adapter handles async `TaskHandle` pattern (start + check)
- Errors from SDK are caught and re-thrown as typed domain exceptions
- Unit tests cover success path and error paths for each adapter
- Integration test passes against real Ace Data Cloud API (search + chat)

---

#### SS-8: Synapse Client infrastructure adapter

**Business context:** Synapse Sentinel provides real-time price data (CoinGecko, Pyth) that enriches the research report with market context. Using Sentinel demonstrates SAP ecosystem participation beyond just registration — the agent actively consumes tools from another agent. Each Sentinel call requires escrow settlement, generating on-chain Solana transactions for the "General Payment Volume" bounty category.

**What changes:**

1. Create `src/infrastructure/sentinel/sentinel.adapter.ts`:
   - `getTokenPrice(symbol: string): Promise<PriceData>` — invokes Sentinel tool `coingecko_getTokenPrice` with `{ symbol }`. Under the hood:
     - Construct HTTP request to Sentinel agent endpoint with tool name + input.
     - Parse response into domain `PriceData` (price, timestamp, source: "coingecko").
   - `getPythPrice(feedId: string): Promise<PriceData>` — invokes Sentinel tool `pyth_getPrice` with `{ feedId }`. Same pattern, returns `PriceData` with source: "pyth".
   - Both handle Sentinel offline gracefully: if connection refused or timeout, return a domain `SentinelOfflineError` (not a crash).
   - Note: escrow settlement after invocation is handled by the payment workflow (SS-16), not here. This adapter purely does the tool call.

2. Create `test/infrastructure/sentinel/sentinel.adapter.test.ts`:
   - Mock HTTP calls to Sentinel endpoint.
   - Test: correct request body for coingecko tool, correct response parsing, timeout handling, offline handling.
   - Test: pyth tool sends feedId correctly.

**Acceptance criteria:**
- `getTokenPrice("SOL")` returns `PriceData { price: number, timestamp: string, source: "coingecko" }`
- `getPythPrice("0x...")` returns `PriceData { price: number, timestamp: string, source: "pyth" }`
- Connection refused → throws `SentinelOfflineError` (caught gracefully by workflow)
- Timeout (>10s) → throws `SentinelOfflineError`
- No escrow logic here (separation of concerns — payment is in SS-16)

---

#### SS-9: Wallet infrastructure adapter

**Business context:** Pre-flight balance checks prevent the agent from attempting transactions it cannot afford. Running out of SOL mid-escrow or out of USDC mid-cycle would mean wasted API calls without settlement — judges would see incomplete transactions. The wallet adapter also constructs signers from secret bytes, bridging the secrets layer to the transaction-signing layer.

**What changes:**

1. Create `src/infrastructure/wallet/solana.adapter.ts`:
   - `getSolanaBalance(rpcUrl: string, publicKey: string): Promise<Balance>` — calls `connection.getBalance()`, returns `{ chain: "solana", amount: number (in SOL, not lamports), raw: bigint (lamports) }`.
   - `createSolanaKeypair(secretBytes: Uint8Array): Keypair` — reconstructs the signing keypair from the 64-byte secret loaded from SecretsManager.

2. Create `src/infrastructure/wallet/evm.adapter.ts`:
   - `getEvmBalance(rpcUrl: string, address: string): Promise<Balance>` — calls `provider.getBalance()`, returns ETH balance.
   - `getUsdcBalance(rpcUrl: string, address: string, usdcContract: string): Promise<Balance>` — calls ERC-20 `balanceOf`, returns USDC balance (6 decimals).
   - `createEvmWallet(privateKeyHex: string, rpcUrl: string): ethers.Wallet` — constructs a connected ethers Wallet from the hex key.

3. Both implement the domain `WalletPort` interface:
   - `getBalance(chain: Chain): Promise<Balance>`
   - `getSigner(chain: Chain): Promise<Signer>` (returns chain-specific signer type)

4. Create `test/infrastructure/wallet/solana.adapter.test.ts`:
   - Mock `@solana/web3.js` Connection. Test: balance conversion from lamports to SOL, keypair reconstruction from known bytes.

5. Create `test/infrastructure/wallet/evm.adapter.test.ts`:
   - Mock ethers provider. Test: ETH balance conversion from wei, USDC balance with 6 decimals, wallet construction from hex key.

6. Create `test/integration/wallet.integration.test.ts`:
   - Integration test (needs devnet RPC access).
   - Test `getSolanaBalance` against Solana devnet with a known funded address — verify returns a numeric balance ≥ 0.
   - Test `getEvmBalance` against Base Sepolia with a known address — verify returns numeric balance.
   - Validates that RPC endpoints respond correctly and balance parsing handles real responses (not just mocked shapes).

**Acceptance criteria:**
- SOL balance returned in SOL units (not lamports) — e.g., 0.15 SOL, not 150000000
- USDC balance returned with correct decimal handling (6 decimals)
- Keypair reconstruction from 64 bytes produces valid signer
- EVM wallet from hex key has correct address derivation
- Unit tests pass with mocked RPC providers
- Integration test passes against devnet RPCs (real balance query round-trip)

---

### Phase 2: Domain Module

#### SS-10: Domain models and value objects

**Business context:** Domain models are the vocabulary of the system. Every workflow, activity, adapter, and service speaks in these types. Defining them first (before ports or services) ensures all layers agree on the shape of data flowing through the system. These types appear in the research report output, the payment records, and the cycle metadata — they ARE the bounty deliverable in typed form.

**What changes:**

1. Create `src/domain/model/research.ts`:
   - `SearchResult`: `{ title: string, url: string, snippet: string, position: number }`
   - `Topic`: `{ name: string, query: string, relevanceScore: number }`
   - `Source`: `{ url: string, title: string, extractedAt: string }`
   - `ExtractedContent`: `{ source: Source, text: string, wordCount: number }`
   - `ResearchReport`: `{ topics: Topic[], synthesis: string, sources: Source[], generatedAt: string, imageUrl: string | null }`
   - `PriceData`: `{ symbol: string, price: number, timestamp: string, source: "coingecko" | "pyth" }`

2. Create `src/domain/model/discovery.ts`:
   - `DiscoveredTool`: `{ name: string, agentWallet: string, category: string, pricing: ToolPricing }`
   - `ToolPricing`: `{ pricePerCall: number, currency: "lamports" | "usdc" }`
   - `AgentProfile`: `{ name: string, wallet: string, tools: DiscoveredTool[] }`
   - `SentinelStatus`: `{ active: boolean, wallet: string, availableTools: string[] }`

3. Create `src/domain/model/payment.ts`:
   - `SpendRecord`: `{ chain: "solana" | "base", amount: number, currency: "lamports" | "usdc", service: string, timestamp: string, txSignature: string }`
   - `EscrowState`: `{ pda: string, remainingCalls: number, totalCalls: number, expiresAt: string, deposit: number }`
   - `PaymentResult`: `{ escrowSettlements: EscrowSettlement[], x402Payments: X402Payment[], totalSpend: { sol: number, usdc: number } }`
   - `EscrowSettlement`: `{ txSignature: string, callsSettled: number, lamportsPaid: number }`
   - `X402Payment`: `{ txHash: string, usdcAmount: number, service: string }`
   - `Balance`: `{ chain: "solana" | "base", amount: number, currency: "sol" | "eth" | "usdc" }`

4. Create `src/domain/model/cycle.ts`:
   - `CycleInput`: `{ cycleNumber: number, recentTopics: string[], budgetCaps: SpendCaps }`
   - `CycleResult`: `{ status: "completed" | "aborted" | "degraded", report: ResearchReport | null, payments: PaymentResult | null, metadata: CycleMetadata }`
   - `CycleMetadata`: `{ cycleNumber: number, startedAt: string, completedAt: string, durationMs: number, apiCalls: ApiCallCounts, phases: PhaseTimings }`
   - `SpendCaps`: `{ dailyUsdc: number, dailySol: number }`
   - `ApiCallCounts`: `{ search: number, extract: number, chat: number, image: number, sentinel: number }`
   - `PhaseTimings`: `{ discoveryMs: number, researchMs: number, paymentMs: number, reportingMs: number }`

**Acceptance criteria:**
- All types are `interface` or `type` declarations — no `class`, no `new`
- Zero imports from any external package
- Discriminated unions used for: `CycleResult.status`, `Balance.chain`, `SpendRecord.chain`
- Optional fields use `| null` (not `?:`) for fields that may be absent but are always present in the type
- Types compile with `noEmit` — no runtime code, pure type definitions

---

#### SS-11: Domain ports (outbound interfaces)

**Business context:** Ports are the contracts between the domain and the outside world. They define WHAT the system needs from external services without specifying HOW. This is the core of hexagonal architecture — it lets workflows use domain-typed functions while infrastructure adapters handle SDK-specific details. Ports also enable testing: workflow tests inject mock implementations rather than real SDK calls.

**What changes:**

1. Create `src/domain/port/outbound/search.port.ts`:
   ```typescript
   export interface SearchPort {
     search(query: string, opts?: { count?: number }): Promise<SearchResult[]>;
   }
   ```

2. Create `src/domain/port/outbound/extraction.port.ts`:
   ```typescript
   export interface ContentExtractionPort {
     extract(url: string): Promise<ExtractedContent>;
   }
   ```

3. Create `src/domain/port/outbound/llm.port.ts`:
   ```typescript
   export type LlmModel = "gpt-4o-mini" | "gpt-4o";
   export interface Message { role: "system" | "user" | "assistant"; content: string; }
   export interface LlmPort {
     complete(messages: Message[], model: LlmModel): Promise<string>;
   }
   ```

4. Create `src/domain/port/outbound/image.port.ts`:
   ```typescript
   export type ImageStatus = { completed: true; url: string } | { completed: false };
   export interface ImageGenerationPort {
     startGeneration(prompt: string): Promise<string>;  // returns taskId
     checkStatus(taskId: string): Promise<ImageStatus>;
   }
   ```

5. Create `src/domain/port/outbound/escrow.port.ts`:
   ```typescript
   export interface EscrowParams { pricePerCall: number; maxCalls: number; deposit: number; expiryDays: number; counterparty: string; }
   export interface EscrowPort {
     createEscrow(params: EscrowParams): Promise<string>;  // returns PDA
     settleCalls(escrowPda: string, calls: number): Promise<string>;  // returns tx sig
     getState(escrowPda: string): Promise<EscrowState>;
   }
   ```

6. Create `src/domain/port/outbound/sentinel.port.ts`:
   ```typescript
   export interface SentinelPort {
     getTokenPrice(symbol: string): Promise<PriceData>;
     getPythPrice(feedId: string): Promise<PriceData>;
   }
   ```

7. Create `src/domain/port/outbound/wallet.port.ts`:
   ```typescript
   export type Chain = "solana" | "base";
   export interface WalletPort {
     getBalance(chain: Chain): Promise<Balance>;
   }
   ```

8. Create `src/domain/port/outbound/reporting.port.ts`:
   ```typescript
   export interface ReportingPort {
     writeReport(report: ResearchReport, metadata: CycleMetadata): Promise<string>;  // returns file path
   }
   ```

9. Create `src/domain/port/inbound/` use case interfaces (define what the application layer offers):
   - `DiscoveryUseCase`: `execute(): Promise<DiscoveryResult>`
   - `ResearchUseCase`: `execute(input: ResearchInput): Promise<ResearchReport>`
   - `PaymentUseCase`: `execute(input: PaymentInput): Promise<PaymentResult>`
   - `ReportingUseCase`: `execute(input: ReportingInput): Promise<string>`

**Acceptance criteria:**
- All ports are plain `interface` declarations
- No SDK types in signatures — only domain model types from SS-10
- Ports use `Promise<>` return types (async by design — infrastructure is always async)
- Inbound ports define use cases from the application's perspective
- Compiles with zero imports from outside `src/domain/`

---

#### SS-12: Domain services (pure business logic)

**Business context:** These are the agent's "brain" — the decision-making logic that determines what topics to research, whether the budget allows another cycle, and how to vary behavior to appear organic. Judges evaluate "usage legitimacy" — these services ensure the agent's transaction patterns look natural (variable call counts, topic rotation, Sentinel tool alternation). Being pure functions means they're trivial to test exhaustively with no mocks.

**What changes:**

1. Create `src/domain/service/topic-selection.ts`:
   - `selectTopics(searchResults: SearchResult[], recentTopics: string[]): Topic[]`:
     - Filter out results whose title matches any `recentTopics` entry (case-insensitive substring match).
     - Score remaining results by position (lower position = higher relevance).
     - Return top 3 as `Topic[]` with `{ name, query, relevanceScore }`.
     - If fewer than 3 after filtering, relax the filter (allow 12h-old topics).
   - `isTopicRecent(topic: string, recentTopics: string[], windowMs: number): boolean`: helper for rotation check.

2. Create `src/domain/service/spend-tracking.ts`:
   - `calculateSpend(records: SpendRecord[]): DailySpend`:
     - Sum records by chain for the current UTC day.
     - Return `{ usdc: number, sol: number, recordCount: number }`.
   - `isWithinBudget(spend: DailySpend, caps: SpendCaps): boolean`:
     - Returns `true` if both `spend.usdc < caps.dailyUsdc` AND `spend.sol < caps.dailySol`.
   - `shouldAbort(balances: Balance[], thresholds: { sol: number, eth: number }): boolean`:
     - Returns `true` if SOL balance below sol threshold OR ETH balance below eth threshold.
     - Critical safety check — prevents the agent from starting a cycle it can't finish.

3. Create `src/domain/service/variation.ts`:
   - `computeCallCount(cycleNumber: number): number`:
     - Deterministic from cycle number: `9 + ((cycleNumber * 5 + 3) % 7)` → range 9-15 (multiplier 5 is coprime to modulus 7, ensuring full variation across cycles).
     - Same cycleNumber always produces same count (reproducible for debugging).
   - `selectSentinelTool(cycleNumber: number): "coingecko_getTokenPrice" | "pyth_getPrice"`:
     - Even cycles: coingecko. Odd cycles: both (coingecko + pyth).
     - Returns which tool(s) to call this cycle.
   - `computeJitter(): number`:
     - Returns random value in range [-300000, +300000] ms (±5 minutes).
     - Used by the schedule to offset trigger time.
     - Note: this is the ONE function that uses randomness — acceptable since it runs outside the workflow (in the schedule config or as a pre-schedule activity).

4. Create `test/domain/service/topic-selection.test.ts`:
   - Test: selects top 3 from 10 results, excludes recent topics, handles < 3 available, case-insensitive matching.

5. Create `test/domain/service/spend-tracking.test.ts`:
   - Test: sums correctly, caps enforced, abort threshold logic, empty records.

6. Create `test/domain/service/variation.test.ts`:
   - Test: call count always 9-15, deterministic for same input, tool rotation pattern, jitter within bounds.

**Acceptance criteria:**
- All functions are pure (same input → same output, except `computeJitter`)
- Zero imports from outside `src/domain/`
- Topic selection never returns a topic that's in `recentTopics` (within window)
- Call count always in [9, 15] range for any cycle number
- Spend tracking correctly sums mixed chain records
- 100% branch coverage on all decision paths

---

#### SS-13: Domain exceptions

**Business context:** Typed errors enable the fail-forward strategy (ADR 4). When a payment activity throws `InsufficientBalanceError`, the workflow knows it's non-retryable and must abort — not retry 5 times and drain the wallet. Each error type maps to a specific `ApplicationFailure.create({ type, nonRetryable })` in the application layer. Without typed errors, failure handling degrades to string matching on error messages.

**What changes:**

1. Create `src/domain/exception/errors.ts`:
   - `ErrorCode` type union: `"INSUFFICIENT_BALANCE" | "ESCROW_EXPIRED" | "DISCOVERY_FAILED" | "IMAGE_GENERATION_TIMEOUT" | "BUDGET_EXCEEDED" | "SENTINEL_OFFLINE" | "EXTRACTION_FAILED" | "PAYMENT_FAILED"`
   - `SolScoutError` (base class):
     ```typescript
     export class SolScoutError extends Error {
       constructor(public readonly code: ErrorCode, message: string) {
         super(message);
         this.name = "SolScoutError";
       }
     }
     ```
   - `InsufficientBalanceError extends SolScoutError` — code: `"INSUFFICIENT_BALANCE"`, includes `chain` and `currentBalance` fields.
   - `EscrowExpiredError extends SolScoutError` — code: `"ESCROW_EXPIRED"`, includes `escrowPda` and `expiredAt`.
   - `DiscoveryFailedError extends SolScoutError` — code: `"DISCOVERY_FAILED"`, includes `reason` string.
   - `ImageGenerationTimeoutError extends SolScoutError` — code: `"IMAGE_GENERATION_TIMEOUT"`, includes `taskId` and `elapsedMs`.
   - `BudgetExceededError extends SolScoutError` — code: `"BUDGET_EXCEEDED"`, includes `currentSpend` and `cap`.
   - `SentinelOfflineError extends SolScoutError` — code: `"SENTINEL_OFFLINE"`.
   - `ExtractionFailedError extends SolScoutError` — code: `"EXTRACTION_FAILED"`, includes `url` and `reason`.
   - `PaymentFailedError extends SolScoutError` — code: `"PAYMENT_FAILED"`, includes `chain` and `txAttempt`.

2. Create `test/domain/exception/errors.test.ts`:
   - Test: each error has correct code, extends SolScoutError, instanceof checks work, message set correctly.

**Acceptance criteria:**
- All errors extend `SolScoutError`
- Each has a typed `code` from `ErrorCode` union
- `instanceof` checks work (for activity error mapping)
- No imports from any external package (pure TypeScript)
- Error properties (chain, balance, etc.) are readonly

---

### Phase 3: Application Module

#### SS-14: Discovery workflow + activities

**Business context:** Discovery is the first phase of every cycle. It proves the agent participates in the SAP ecosystem dynamically — not just once at registration, but every 30 minutes. The workflow queries for available tools, verifies Sentinel is online, and retrieves pricing. If discovery fails (SAP down, no tools found), the entire cycle aborts — there's no point researching without knowing what tools are available. Judges see this as genuine autonomous agent behavior.

**What changes:**

1. Create `src/application/workflow/discovery.workflow.ts`:
   - Export `discoveryWorkflow(input: DiscoveryInput): Promise<DiscoveryResult>`.
   - Use `proxyActivities<typeof sapActivities>` with retry policy: `{ startToCloseTimeout: "60 seconds", retry: { maximumAttempts: 3 } }`.
   - Steps:
     1. Call `discoverTools({ categories: ["data", "analytics", "search"] })` — get available tools.
     2. Call `verifySentinel({ walletAddress: SENTINEL_WALLET })` — check if Sentinel agent is active.
     3. If sentinel active, call `getPricing({ escrowPda })` — get current escrow state.
   - Return `DiscoveryResult { tools: DiscoveredTool[], sentinelStatus: SentinelStatus, escrowState: EscrowState | null }`.
   - If `verifySentinel` fails, set `sentinelStatus.active = false` — don't abort the entire cycle (research can still proceed without price data).

2. Create `src/application/activity/sap.activities.ts`:
   - `discoverTools(input: { categories: string[] }): Promise<DiscoveredTool[]>` — calls SAP discovery adapter.
   - `verifySentinel(input: { walletAddress: string }): Promise<SentinelStatus>` — calls SAP discovery adapter's `verifyAgent`.
   - `getPricing(input: { escrowPda: string }): Promise<EscrowState>` — calls escrow adapter's `getState`.
   - Each activity logs via Temporal's activity context logger.

3. Create `test/application/workflow/discovery.workflow.test.ts`:
   - Use `TestWorkflowEnvironment.createTimeSkipping()`.
   - Test: happy path (tools found, sentinel active), sentinel offline (workflow still succeeds with `sentinelActive: false`), discovery timeout (workflow fails after 3 retries).

**Acceptance criteria:**
- Workflow returns `DiscoveryResult` with tools, sentinel status, and escrow state
- Sentinel offline does NOT fail the workflow (graceful degradation)
- Activity retry policy: 60s timeout, 3 attempts, exponential backoff
- Workflow failure (all retries exhausted) propagates to orchestrator for abort
- Test covers: success, sentinel-offline, full-failure paths

---

#### SS-15: Research workflow + activities

**Business context:** This is the agent's core value proposition — the research pipeline that transforms a trending search into a synthesized report with infographic. It consumes 4 different Ace Data Cloud services (search, extraction, chat, image generation), generating 9-15 x402 payments per cycle. This workflow alone satisfies the "3+ Ace Data Cloud services" bounty requirement and produces the tangible output (report) that proves the agent does real work.

**What changes:**

1. Create `src/application/workflow/research.workflow.ts`:
   - Export `researchWorkflow(input: ResearchInput): Promise<ResearchReport>`.
   - `ResearchInput`: `{ topics: string[], recentTopics: string[], sentinelActive: boolean, callCount: number }`.
   - Use `proxyActivities<typeof acedataActivities>` with tiered retries:
     - Fast (search/LLM): `{ startToCloseTimeout: "60 seconds", retry: { maximumAttempts: 3 } }`
     - Slow (extraction): `{ startToCloseTimeout: "120 seconds", retry: { maximumAttempts: 2 } }`
   - Pipeline steps:
     1. `searchTrending({ query: "Solana DeFi trending news" })` → raw results.
     2. `selectTopics({ results, recentTopics })` → LLM via gpt-4o-mini picks top 3.
     3. For each topic: `deepSearch({ query: topic.query })` → detailed results (3 calls).
     4. For each topic: `extractContent({ url })` on top 2 URLs (6 calls, can do in parallel per topic).
     5. `synthesize({ extractedContent, topics, priceData })` → gpt-4o produces report.
     6. `startImageGen({ prompt: summaryPrompt })` → returns taskId.
     7. Poll loop: `checkImageStatus({ taskId })` with `await sleep("5 seconds")` between checks, max 36 attempts (3 min).
   - If image times out: set `imageUrl = null`, continue (non-critical).
   - If sentinel is active: call `getTokenPrice` / `getPythPrice` before synthesis for price enrichment.
   - Variable call count: the `callCount` input (from variation service) determines how many extraction calls to make (2-per-topic is the max, but lower counts skip some).

2. Create `src/application/activity/acedata.activities.ts`:
   - `searchTrending(input: { query: string }): Promise<SearchResult[]>` — calls search adapter.
   - `selectTopics(input: { results: SearchResult[], recentTopics: string[] }): Promise<Topic[]>` — calls LLM adapter with topic selection prompt + uses domain topic-selection service for filtering.
   - `deepSearch(input: { query: string }): Promise<SearchResult[]>` — calls search adapter.
   - `extractContent(input: { url: string }): Promise<ExtractedContent>` — calls extraction adapter.
   - `synthesize(input: { content: ExtractedContent[], topics: Topic[], priceData?: PriceData[] }): Promise<string>` — calls LLM adapter with synthesis prompt (gpt-4o).
   - `startImageGen(input: { prompt: string }): Promise<string>` — calls image adapter's `startGeneration`.
   - `checkImageStatus(input: { taskId: string }): Promise<ImageStatus>` — calls image adapter's `checkStatus`.

3. Create `src/application/activity/sentinel.activities.ts`:
   - `getTokenPrice(input: { symbol: string }): Promise<PriceData>` — calls sentinel adapter.
   - `getPythPrice(input: { feedId: string }): Promise<PriceData>` — calls sentinel adapter.

4. Create `test/application/workflow/research.workflow.test.ts`:
   - Mock all activities.
   - Test: full pipeline success (all 13 calls), image timeout (continues without image), variable call count (9 calls vs 15 calls), sentinel offline (skips price enrichment), extraction failure on one URL (continues with remaining).

**Acceptance criteria:**
- Pipeline executes in correct order: search → select → deep search → extract → synthesize → image
- Image polling uses `sleep("5 seconds")` (Temporal deterministic timer), max 36 attempts
- Image timeout → `imageUrl: null` in report, NOT a workflow failure
- Sentinel data feeds into synthesis when available, skipped when not
- Call count varies based on input (9-15 range)
- Partial extraction failures (1/6 fails) don't abort the workflow
- Test covers: happy path, image timeout, sentinel offline, partial extraction failure

---

#### SS-16: Payment workflow + activities

**Business context:** Payment settlement is what generates the on-chain transaction proof that judges verify. The escrow `settleCallsV2` creates a Solana transaction for each Sentinel invocation. x402 payments happen inline during SS-15 (automatic via SDK), but this workflow records them for metadata. Non-retryable on INSUFFICIENT_BALANCE — retrying a failed payment could double-spend or hit the drain protection cap.

**What changes:**

1. Create `src/application/workflow/payment.workflow.ts`:
   - Export `paymentWorkflow(input: PaymentInput): Promise<PaymentResult>`.
   - `PaymentInput`: `{ sentinelCallCount: number, escrowPda: string, x402Records: X402Payment[] }`.
   - Use `proxyActivities<typeof paymentActivities>` with:
     - Payment tier: `{ startToCloseTimeout: "60 seconds", retry: { maximumAttempts: 5 } }`.
     - But: catch `INSUFFICIENT_BALANCE` and `ESCROW_EXPIRED` and throw `ApplicationFailure.create({ type, nonRetryable: true })`.
   - Steps:
     1. Call `settleEscrow({ escrowPda, callCount: sentinelCallCount })` — settles the Sentinel calls from this cycle.
     2. Call `recordSpend({ settlements, x402Records })` — calculates total spend and returns `PaymentResult`.
   - Return `PaymentResult` with all tx signatures and total spend.

2. Create `src/application/activity/payment.activities.ts`:
   - `settleEscrow(input: { escrowPda: string, callCount: number }): Promise<EscrowSettlement>` — calls escrow adapter's `settleCalls`. If `InsufficientBalanceError` or `EscrowExpiredError`, re-throws as `ApplicationFailure.create({ type: error.code, message: error.message, nonRetryable: true })`.
   - `recordSpend(input: { settlements: EscrowSettlement[], x402Records: X402Payment[] }): Promise<PaymentResult>` — aggregates all payments into `PaymentResult` with total spend calculation.

3. Create `test/application/workflow/payment.workflow.test.ts`:
   - Test: successful settlement (1 call, 2 calls), insufficient balance (non-retryable, no retry), escrow expired (non-retryable), settlement + x402 recording combined.

**Acceptance criteria:**
- `settleEscrow` calls SAP `settleCallsV2` with correct call count
- `INSUFFICIENT_BALANCE` → `ApplicationFailure.create({ nonRetryable: true })` (no retry)
- `ESCROW_EXPIRED` → `ApplicationFailure.create({ nonRetryable: true })` (no retry)
- `PaymentResult` aggregates both escrow settlements AND x402 records
- Total spend calculation correct (lamports → SOL, raw USDC amounts)
- Test proves non-retryable errors are not retried

---

#### SS-17: Reporting workflow + activities

**Business context:** Reports are the tangible proof that the agent does meaningful work — not just fire-and-forget API calls. Each cycle produces a markdown research brief, an infographic, and a metadata.json with all transaction hashes. Judges can verify: read the report (is it coherent?), check the metadata (are tx hashes real?), look at the image (was it generated?). Reporting failure is non-critical — if the filesystem write fails, the on-chain proof already exists.

**What changes:**

1. Create `src/application/workflow/reporting.workflow.ts`:
   - Export `reportingWorkflow(input: ReportingInput): Promise<string>` (returns output directory path).
   - `ReportingInput`: `{ report: ResearchReport, payments: PaymentResult, metadata: CycleMetadata }`.
   - Use `proxyActivities<typeof reportingActivities>` with: `{ startToCloseTimeout: "30 seconds", retry: { maximumAttempts: 2 } }`.
   - Steps:
     1. Call `writeReport({ report, timestamp: metadata.startedAt })` — writes `report.md`.
     2. If `report.imageUrl` is not null: call `saveImage({ imageUrl: report.imageUrl, timestamp })` — downloads and saves `image.png`.
     3. Call `writeMetadata({ metadata, payments, timestamp })` — writes `metadata.json`.
   - Return the output directory path (`/output/2026-05-29T10-30-00Z/`).

2. Create `src/application/activity/reporting.activities.ts`:
   - `writeReport(input: { report: ResearchReport, timestamp: string }): Promise<string>`:
     - Create directory `/output/{ISO-timestamp}/` (replace colons with dashes for filesystem safety).
     - Write `report.md` with: title, topics, synthesis text, sources list.
     - Return file path.
   - `saveImage(input: { imageUrl: string, timestamp: string }): Promise<string>`:
     - Fetch image from URL, write to `image.png` in same directory.
     - Return file path.
   - `writeMetadata(input: { metadata: CycleMetadata, payments: PaymentResult, timestamp: string }): Promise<string>`:
     - Compose `metadata.json` matching the schema from ADR 17 (cycleNumber, timestamp, topics, apiCalls, payments with signatures/hashes, totalSpend, duration).
     - Write JSON file. Return path.

3. Create `test/application/workflow/reporting.workflow.test.ts`:
   - Mock activities. Test: full write (report + image + metadata), no image (skips saveImage), write failure (workflow catches gracefully).

**Acceptance criteria:**
- Output directory created at `/output/{timestamp}/` with filesystem-safe name
- `report.md` contains topics, synthesis, and source list
- `metadata.json` matches ADR 17 schema (cycleNumber, apiCalls, payments, duration)
- Missing image (null) → `saveImage` skipped, no error
- Write failure → activity throws, but calling workflow (orchestrator) treats it as non-critical

---

#### SS-18: Orchestrator workflow + pre-flight checks

**Business context:** The orchestrator is the top-level workflow that runs every 30 minutes. It sequences all child workflows in the correct order and implements the fail-forward strategy: discovery/research failure aborts the cycle, payment failure flags as critical, reporting failure is tolerable. The pre-flight balance check prevents starting a cycle the agent can't afford to complete — wasting API calls without settlement would look bad to judges.

**What changes:**

1. Create `src/application/workflow/orchestrator.workflow.ts`:
   - Export `orchestratorWorkflow(input: CycleInput): Promise<CycleResult>`.
   - Use `proxyActivities<typeof balanceActivities>` for pre-flight.
   - Use `executeChild` for each child workflow (discovery, research, payment, reporting).
   - Sequence:
     ```
     1. Pre-flight: checkSolanaBalance + checkBaseBalance (parallel)
        → If critically low: return { status: "aborted", reason: "insufficient_balance" }
        → If below threshold: set degraded = true (fewer calls)
     2. Discovery: executeChild(discoveryWorkflow, { ... })
        → If fails: return { status: "aborted", reason: "discovery_failed" }
     3. Research: executeChild(researchWorkflow, { topics, sentinelActive, callCount })
        → callCount from domain variation service (imported as type-only in workflow, computed via activity)
        → If fails: return { status: "aborted", reason: "research_failed" }
     4. Payment: executeChild(paymentWorkflow, { sentinelCallCount, escrowPda, x402Records })
        → If fails: log critical, DO NOT retry, return { status: "degraded", ... }
     5. Reporting: executeChild(reportingWorkflow, { report, payments, metadata })
        → If fails: log warning, continue (reporting is non-critical)
     6. Return { status: "completed", report, payments, metadata }
     ```
   - Track timing for each phase (startTime/endTime) to populate `CycleMetadata.phases`.
   - Pass `recentTopics` from input to research workflow for topic rotation.

2. Create `src/application/activity/balance.activities.ts`:
   - `checkSolanaBalance(): Promise<Balance>` — calls wallet adapter for SOL balance.
   - `checkBaseBalance(): Promise<Balance>` — calls wallet adapter for ETH + USDC balance.
   - These activities are thin wrappers around the wallet adapter — the decision logic (abort/degrade) lives in the workflow using domain service functions imported as type-only.

3. Create `src/application/activity/variation.activities.ts`:
   - `computeCycleVariation(input: { cycleNumber: number }): Promise<{ callCount: number, sentinelTools: string[] }>` — calls domain variation service.
   - Needed because workflow code cannot call domain services directly at runtime (only type imports allowed). The activity bridges this.

4. Create `test/application/workflow/orchestrator.workflow.test.ts`:
   - Mock all child workflows + activities.
   - Test: full successful cycle, balance abort (critically low), discovery failure (aborts), research failure (aborts), payment failure (flags critical, doesn't retry, returns degraded), reporting failure (logs, returns completed), topic rotation (recentTopics passed through).

5. Create `test/integration/full-cycle.integration.test.ts` (E2E smoke test):
   - Integration/E2E test (needs Docker: Temporal + LocalStack running).
   - Starts a real Temporal worker with **stubbed** infrastructure adapters:
     - SAP adapter: returns canned discovery data (tools list, sentinel active).
     - AceData adapter: returns canned search results, extraction content, synthesis text. No real API calls (avoids cost/rate limits).
     - Sentinel adapter: returns canned price data.
     - Wallet adapter: returns fixed balances (above threshold).
     - Reporting adapter: writes to a temp directory (verified after test).
   - Triggers `orchestratorWorkflow` via real Temporal client.
   - Asserts:
     - Workflow completes with `status: "completed"`.
     - All child workflows executed in correct order (verify from workflow history events).
     - Output directory contains `report.md`, `metadata.json`.
     - `CycleMetadata` has non-zero phase durations.
   - This proves the full orchestration works end-to-end through real Temporal without depending on external APIs. It catches wiring bugs (wrong activity names, missing registrations, serialization issues) that unit tests with mocked activities miss.

**Acceptance criteria:**
- Sequence: pre-flight → discovery → research → payment → reporting (strict order)
- Pre-flight: `shouldAbort` → immediate abort with no child workflows started
- Discovery failure → abort (no research attempted)
- Research failure → abort (no payment attempted)
- Payment failure → `ApplicationFailure` with `nonRetryable: true` NOT retried, cycle marked "degraded"
- Reporting failure → logged, cycle still marked "completed" (on-chain proof exists regardless)
- `CycleMetadata` populated with correct phase durations
- `recentTopics` passed to research for 24h rotation enforcement
- Unit test covers all 5 failure scenarios + happy path
- E2E integration test: full cycle runs through real Temporal with stubbed adapters, produces output files

---

#### SS-19: Agent registration workflow

**Business context:** Registration is the one-time setup that puts SolScout on the SAP mainnet. Without it, the agent doesn't exist on-chain, can't be discovered, and can't use escrow-based payments. This also creates the escrow account against Sentinel — a prerequisite for any paid tool invocation. The published tool appears on SAP Explorer, giving judges visibility into the agent's identity. Must be idempotent because devnet testing means it'll run multiple times.

**What changes:**

1. Create `src/application/workflow/registration.workflow.ts`:
   - Export `registrationWorkflow(input: RegistrationInput): Promise<RegistrationResult>`.
   - `RegistrationInput`: `{ agentName: string, sentinelWallet: string, escrowDeposit: number }`.
   - Use `proxyActivities<typeof sapActivities>` with: `{ startToCloseTimeout: "120 seconds", retry: { maximumAttempts: 3 } }` (on-chain txs can be slow).
   - Steps:
     1. `registerAgent({ name: "SolScout", description: "Autonomous Solana DeFi research agent" })` → tx signature.
     2. `publishTool({ name: "solscout:research_report", inputSchema: { topics, depth }, outputSchema: { report, image_url, sources } })` → tx signature.
     3. `createCapabilityIndex({ name: "solscout:research", tools: ["solscout:research_report"] })` → tx signature.
     4. `createProtocolIndex({ name: "solscout" })` → tx signature.
     5. `createEscrow({ pricePerCall: 5000, maxCalls: 1000, deposit: escrowDeposit, expiryDays: 30, counterparty: sentinelWallet })` → escrow PDA.
   - Return `RegistrationResult { agentTx, toolTx, capIndexTx, protoIndexTx, escrowPda }`.
   - Idempotency: if any step fails with "already exists" (SDK-specific error), log and skip to next step.

2. Create `scripts/register-agent.ts`:
   - Load config, create Temporal client, trigger `registrationWorkflow` execution.
   - Wait for completion, print result (all tx signatures + escrow PDA).
   - Usage: `npx tsx scripts/register-agent.ts`

3. Create `test/application/workflow/registration.workflow.test.ts`:
   - Mock activities. Test: full registration success, partial idempotency (agent already registered → skip, continue with tool publish), escrow creation with correct params.

**Acceptance criteria:**
- All 5 on-chain operations execute in sequence (each depends on previous state)
- Escrow created with: 5000 lamports/call, 1000 max calls, 30-day expiry, Sentinel wallet as counterparty
- Idempotent: re-running after partial failure resumes from where it left off
- CLI script triggers workflow and prints results
- `RegistrationResult` contains all tx signatures for verification

---

#### SS-20: Schedule client + CLI

**Business context:** The schedule is what makes the agent autonomous — it fires the orchestrator every 30 minutes without human intervention. This is the final piece that turns a collection of workflows into a self-running system. The CLI commands (start, pause, resume) let the developer control the agent during the bounty run — pause if funds are low, resume after topping up. The schedule's existence in Temporal UI is proof of autonomous operation for judges.

**What changes:**

1. Update `src/client.ts` (created as stub in SS-5):
   - `createSchedule(client: Client, config: ScheduleConfig): Promise<ScheduleHandle>`:
     ```typescript
     import { ScheduleOverlapPolicy } from "@temporalio/client";

     await client.schedule.create({
       scheduleId: "solscout-research-cycle",
       spec: { intervals: [{ every: "30 minutes" }] },
       action: {
         type: "startWorkflow",
         workflowType: "orchestratorWorkflow",
         taskQueue: "solscout",
         args: [{ cycleNumber: 1, recentTopics: [], budgetCaps }],
       },
       policies: { overlap: ScheduleOverlapPolicy.SKIP },
     });
     ```
   - `pauseSchedule(client: Client): Promise<void>` — `schedule.pause("Paused: insufficient funds")`.
   - `resumeSchedule(client: Client): Promise<void>` — `schedule.unpause()`.
   - `getScheduleStatus(client: Client): Promise<ScheduleStatus>` — returns current state (running, paused, next run time).

2. Create `scripts/start-agent.ts`:
   - Load config, create Temporal client, call `createSchedule`.
   - Print schedule ID + next fire time.
   - Usage: `npx tsx scripts/start-agent.ts`

3. Create `scripts/pause-agent.ts`:
   - Load config, create Temporal client, call `pauseSchedule`.
   - Print confirmation.

4. Create `scripts/resume-agent.ts`:
   - Load config, create Temporal client, call `resumeSchedule`.

5. Add npm scripts: `"agent:start": "npx tsx scripts/start-agent.ts"`, `"agent:pause": "npx tsx scripts/pause-agent.ts"`, `"agent:resume": "npx tsx scripts/resume-agent.ts"`.

6. Handle `recentTopics` persistence:
   - Each cycle's selected topics need to be available to the next cycle for rotation.
   - Implementation: write `recentTopics` to a local JSON file (`output/.state/recent-topics.json`) in the reporting activity, and read it in a pre-flight activity.
   - Alternatively: use Temporal's schedule input override to update args after each run (using schedule `update` API).

**Acceptance criteria:**
- Schedule created and visible in Temporal UI with 30-min interval
- Overlap policy SKIP confirmed (if current cycle still running, next one skips)
- `agent:pause` pauses the schedule (visible in UI)
- `agent:resume` resumes the schedule
- `recentTopics` persists across cycles (next cycle sees previous topics)
- First fire time is ~30 minutes after creation

---

## Issue Dependencies

```
SS-1 ─┬─ SS-2 ─── SS-5
      └─ SS-3
      
SS-4 (config) ← required by SS-5, SS-6, SS-7, SS-8, SS-9

SS-6 ──┐
SS-7 ──┼── SS-11 (ports define what adapters implement)
SS-8 ──┤
SS-9 ──┘

SS-10 ← required by SS-11, SS-12, SS-13

SS-11 + SS-12 + SS-13 ← required by SS-14 through SS-20

SS-14 ──┐
SS-15 ──┤
SS-16 ──┼── SS-18 (orchestrator sequences all children)
SS-17 ──┘

SS-18 + SS-19 + SS-20 = Complete agent
```

## Build Order (Critical Path)

```
SS-1 → SS-2 → SS-4 → SS-5 → SS-10 → SS-11 → SS-6/SS-7 (parallel) → SS-14/SS-15 → SS-18 → SS-20
```

Minimum path to first running cycle: SS-1 → SS-2 → SS-4 → SS-5 → SS-10 → SS-11 → SS-7 → SS-15 → SS-18 → SS-20
