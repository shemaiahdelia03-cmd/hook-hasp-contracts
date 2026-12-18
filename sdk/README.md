# @hook-hasp/sdk

TypeScript SDK for Hook-Hasp (Latch) Soroban smart accounts. Provides typed client bindings,
session-policy rule management, offline session pre-validation, and a JSON-RPC error parser.

---

## Installation

```bash
npm install @hook-hasp/sdk @stellar/stellar-sdk
```

**Peer dependency:** `@stellar/stellar-sdk ^13.1.0`

---

## ESM / CJS usage

The package ships as ESM (`"type": "module"` in `package.json`). Import with the `.js` extension
in your TypeScript source when using `NodeNext` module resolution (the default for this package):

```typescript
// ESM (recommended)
import { LatchSmartAccountClient, simulateSessionPolicyCall } from "@hook-hasp/sdk";

// CJS environments (via dynamic import)
const { LatchSmartAccountClient } = await import("@hook-hasp/sdk");
```

---

## TypeScript configuration

Add to your `tsconfig.json`:

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "strict": true
  }
}
```

---

## Quick-start

```typescript
import { Networks, rpc } from "@stellar/stellar-sdk";
import {
  LatchSmartAccountClient,
  SessionPolicyClient,
  encodeSessionPolicyParams,
  simulateSessionPolicyCall,
} from "@hook-hasp/sdk";

const server = new rpc.Server("https://soroban-testnet.stellar.org");

// 1. Connect to a deployed smart account
const account = new LatchSmartAccountClient({
  contractId: "C...",
  rpcUrl: "https://soroban-testnet.stellar.org",
  networkPassphrase: Networks.TESTNET,
});

// 2. Build a session context rule
const policyMap = new Map();
policyMap.set("C...<session-policy-id>", encodeSessionPolicyParams(["transfer", "swap"]));

const addRuleOp = account.buildAddContextRuleOp(
  { kind: "CallContract", contractAddress: "C...<target>" },
  "my-session",
  undefined,                                      // no ledger expiry
  [{ kind: "Delegated", address: "G...<key>" }],
  policyMap
);

// 3. Pre-validate a call before submitting
const result = simulateSessionPolicyCall(
  [{ smartAccount: "C...", contextRuleId: 0, allowedFns: ["transfer"], targetContract: "C...", validUntilLedger: 999999 }],
  { targetContract: "C...", fnName: "transfer", currentLedger: 100, contextRuleType: "CallContract" }
);
console.log(result.allowed); // true
```

---

## API reference

For the full API reference — including every exported class, function, type, parameter table,
and runnable recipes — see [`../docs/SDK_API_REFERENCE.md`](../docs/SDK_API_REFERENCE.md).

---

## Recipes

The API reference includes five complete copy-pasteable recipes:

1. **Counterfactual address lookup** — derive an account address without deploying
2. **Adding a `CallContract` rule** — set up a session key with method allowlist
3. **Offline session permission pre-check** — validate before submitting a transaction
4. **Parsing Soroban simulation errors** — user-friendly error messages from RPC failures
5. **Multi-signer transaction assembly** — build a transaction authorized by multiple signers

---

## License

MIT
