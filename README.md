# soroban-sdk-typescript
 

> A fully typed, chainable TypeScript SDK for building on Soroban (Stellar)
> — wrapping RPC, transaction building, contract invocations, and wallet
> auth into one clean developer experience.

[![npm version](https://img.shields.io/npm/v/@stellarforge/soroban-sdk.svg)](https://npmjs.com/package/@stellarforge/soroban-sdk)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![TypeScript](https://img.shields.io/badge/TypeScript-strict-blue)](https://www.typescriptlang.org/)
[![Drips Wave](https://img.shields.io/badge/Drips-Wave%20Program-blue)](https://drips.network)

---

## Overview

The official `@stellar/stellar-sdk` is powerful but low-level — developers
building Soroban dApps end up writing hundreds of lines of boilerplate for
simulation, fee bumping, error handling, and wallet integration.

`soroban-sdk-typescript` provides a **high-level, ergonomic abstraction**:
```ts
import { SorobanClient } from "@stellarforge/soroban-sdk";

const client = new SorobanClient({
  rpcUrl: "https://soroban-testnet.stellar.org",
  networkPassphrase: Networks.TESTNET,
  wallet: new FreighterAdapter(),
});

// Invoke a contract in 3 lines
const result = await client
  .contract("CXXX...contractId")
  .invoke("transfer", { from, to, amount })
  .sign()
  .send();
```

No XDR wrangling. No manual simulation. Just clean, typed, chainable code.

---

## Technical Architecture

### Module Overview
```
SorobanClient (entry point)
├── .contract(id)         → ContractInvoker
│     ├── .invoke()       → TransactionBuilder
│     │     ├── .simulate()
│     │     ├── .sign()
│     │     └── .send()   → TxResult
│     └── .read()         → LedgerReader
├── .rpc                  → RpcClient (raw JSON-RPC access)
├── .wallet               → WalletAdapter (Freighter / xBull / Keypair)
└── .events               → EventSubscriber (poll or stream)
```

### Wallet Adapters
```ts
// Browser (Freighter extension)
const wallet = new FreighterAdapter();

// Browser (xBull)
const wallet = new XBullAdapter();

// Node.js (raw keypair — for scripts/tests)
const wallet = new KeypairAdapter(Keypair.fromSecret("S..."));
```

### Error Handling

All SDK errors extend `SorobanError` with a typed `code` enum:
```ts
try {
  await client.contract(id).invoke("mint", args).sign().send();
} catch (err) {
  if (err instanceof SorobanError) {
    switch (err.code) {
      case ErrorCode.INSUFFICIENT_FEE: // handle
      case ErrorCode.SIMULATION_FAILED: // handle
      case ErrorCode.TX_REJECTED: // handle
    }
  }
}
```

---

## 🌊 Drips Wave Program

This repository is an **active participant in the
[Drips Wave Program](https://drips.network)** — contributors earn crypto
rewards for solving clearly scoped GitHub issues.

### How to Participate

1. **Find an Issue**
   Visit the [Issues tab](../../issues) and look for:
   - 🟢 `drips:trivial` — Add JSDoc comments, improve error messages,
     write usage examples (~1–2 hrs)
   - 🟡 `drips:medium` — New wallet adapter (xBull, Albedo), additional
     RPC method wrapper, Vitest test suite for a module (~4–8 hrs)
   - 🔴 `drips:high` — Browser/Node isomorphic split, streaming event
     subscriber, full integration test suite against Testnet (~1–3 days)

2. **Register on Drips**
   - Visit [drips.network](https://drips.network)
   - Connect your Ethereum-compatible wallet
   - Search for **`soroban-sdk-typescript`** under "Explore"

3. **Claim an Issue**
   - Comment: `"Claiming via Drips Wave — ETA [X days]"`
   - Maintainer assigns you and locks the bounty on Drips

4. **Open a PR**
   - All public API changes must update the corresponding `.d.ts` types
   - New modules require unit tests (Vitest) and a usage example
   - Run `npm run type-check && npm test` before submitting

5. **Earn Rewards**
   Bounties (USDC/DAI) are listed per issue. Auto-released on PR merge.

---

## Project Structure
```
soroban-sdk-typescript/
├── src/
│   ├── client/           # SorobanClient main entry point
│   ├── contracts/        # ContractInvoker, LedgerReader
│   ├── transactions/     # TransactionBuilder, fee estimation
│   ├── rpc/              # Raw JSON-RPC method wrappers
│   ├── auth/             # WalletAdapter interface + implementations
│   ├── utils/            # XDR helpers, base64, network utils
│   ├── types/            # All shared TypeScript types & interfaces
│   └── errors/           # SorobanError, ErrorCode enum
├── examples/
│   ├── node/             # Node.js keypair signing example
│   ├── browser/          # Vanilla browser Freighter example
│   └── nextjs/           # Next.js App Router integration example
├── tests/
│   ├── unit/             # Per-module Vitest unit tests
│   ├── integration/      # Live Testnet integration tests
│   └── fixtures/         # Mock RPC responses, test contracts
├── docs/
│   ├── api/              # Auto-generated TypeDoc API reference
│   └── guides/           # How-to guides (auth, events, batching)
├── scripts/              # Release, changelog automation
├── tsup.config.ts        # Dual ESM/CJS bundle config
└── vitest.config.ts
```

---

## Getting Started
```bash
npm install @stellarforge/soroban-sdk

# Run tests
npm test

# Build for publishing
npm run build
```

---

## License

MIT © waveforge-labs contributors
