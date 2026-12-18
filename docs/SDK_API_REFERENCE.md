# @hook-hasp/sdk — API Reference & Developer Cookbook

Complete reference for every exported symbol in `@hook-hasp/sdk` and the JSON-RPC error parser in
`client/src/error-parser.ts`, plus five copy-pasteable integration recipes.

**Quick navigation:**

1. [Installation & setup](#1-installation--setup)
2. [`LatchSmartAccountClient`](#2-latchsmartaccountclient)
3. [`SessionPolicyClient`](#3-sessionpolicyclient)
4. [Policy parameter encoders](#4-policy-parameter-encoders)
5. [`simulateSessionPolicyCall`](#5-simulatesessionpolicycall)
6. [`simulateTransactionWithSessionPolicy`](#6-simulatetransactionwithsessionpolicy)
7. [Core types](#7-core-types)
8. [JSON-RPC error parser](#8-json-rpc-error-parser)
9. [Recipes](#9-recipes)

---

## 1. Installation & setup

```bash
npm install @hook-hasp/sdk @stellar/stellar-sdk
```

**Peer dependency:** `@stellar/stellar-sdk ^13.1.0`

### TypeScript configuration

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true
  }
}
```

### Source files

| Exported from | Source |
|---|---|
| `LatchSmartAccountClient`, `SmartAccountClientOptions` | `sdk/src/smart-account.ts` |
| `SessionPolicyClient`, `encodeSessionPolicyParams`, `encodeRecipientAllowlistParams` | `sdk/src/policies.ts` |
| `simulateSessionPolicyCall`, `simulateTransactionWithSessionPolicy` | `sdk/src/session-simulator.ts` |
| `SignerType`, `ContextRuleType`, `ContextRule`, `SessionPolicyRule`, `DeployedContractRecord`, `SimulatedContractCall`, `SessionSimulationResult` | `sdk/src/types.ts` |
| `parseSorobanRpcError`, `ParsedSorobanError`, `SOROBAN_ERROR_DICTIONARY` | `client/src/error-parser.ts` |

---

## 2. `LatchSmartAccountClient`

Typed bindings for the `LatchSmartAccount` Soroban contract. Wraps low-level XDR construction and
RPC simulation behind a typed TypeScript interface.

**Source:** `sdk/src/smart-account.ts`

### Constructor

```typescript
new LatchSmartAccountClient(options: SmartAccountClientOptions)
```

#### `SmartAccountClientOptions`

| Field | Type | Description |
|---|---|---|
| `contractId` | `string` | Bech32m contract address (`C...`) of the deployed smart account |
| `rpcUrl` | `string` | Soroban RPC endpoint URL |
| `networkPassphrase` | `string` | Stellar network passphrase — use `Networks.TESTNET` or `Networks.PUBLIC` |

**Example:**

```typescript
import { Networks } from "@stellar/stellar-sdk";
import { LatchSmartAccountClient } from "@hook-hasp/sdk";

const client = new LatchSmartAccountClient({
  contractId: "CAABC...123",
  rpcUrl: "https://soroban-testnet.stellar.org",
  networkPassphrase: Networks.TESTNET,
});
```

### Properties

| Property | Type | Description |
|---|---|---|
| `contract` | `Contract` | Underlying `@stellar/stellar-sdk` `Contract` instance |
| `server` | `rpc.Server` | Soroban RPC server instance |
| `networkPassphrase` | `string` | Network passphrase used for transaction building |

---

### `buildBatchAddSignerOp`

Builds a `batch_add_signer` operation that appends one or more signers to an existing context rule
in a single transaction operation.

```typescript
buildBatchAddSignerOp(
  contextRuleId: number,
  signers: SignerType[]
): xdr.Operation
```

| Parameter | Type | Description |
|---|---|---|
| `contextRuleId` | `number` | `u32` ID of the target context rule on the smart account |
| `signers` | `SignerType[]` | Array of signers to add; must not exceed `MAX_SIGNERS = 20` total after addition |

**Returns:** `xdr.Operation` — include this in a `TransactionBuilder.addOperation()` call.

**Throws:** Does not throw directly; the on-chain contract will raise `Error(Contract, #3000)` if
the context rule does not exist, or exceed-signer errors if the limit is breached.

**Example:**

```typescript
const op = client.buildBatchAddSignerOp(0, [
  { kind: "Delegated", address: "GABCD..." },
  { kind: "External", verifier: "CABC...", keyData: new Uint8Array(65) },
]);
```

---

### `buildAddContextRuleOp`

Builds an `add_context_rule` operation that creates a new authorization context on the smart
account, specifying its type, name, optional expiry, authorized signers, and attached policies.

```typescript
buildAddContextRuleOp(
  contextType: ContextRuleType,
  name: string,
  validUntil: number | undefined,
  signers: SignerType[],
  policies: Map<string, xdr.ScVal>
): xdr.Operation
```

| Parameter | Type | Description |
|---|---|---|
| `contextType` | `ContextRuleType` | The rule's scope: `Default`, `CallContract`, or `CreateContract` — see [§7](#7-core-types) |
| `name` | `string` | Human-readable label for the context rule (stored on-chain as a Soroban `String`) |
| `validUntil` | `number \| undefined` | Ledger sequence number after which the rule expires; `undefined` = no expiry |
| `signers` | `SignerType[]` | Signers authorized under this rule — `Delegated` (Ed25519 key address) or `External` (verifier + raw key bytes) |
| `policies` | `Map<string, xdr.ScVal>` | Map from policy contract address (`C...`) to its encoded params — use `encodeSessionPolicyParams` or `encodeRecipientAllowlistParams` to build values |

**Returns:** `xdr.Operation`

**Example:**

```typescript
import { encodeSessionPolicyParams } from "@hook-hasp/sdk";

const policyMap = new Map([
  ["C...<session-policy>", encodeSessionPolicyParams(["transfer", "swap"])],
]);

const op = client.buildAddContextRuleOp(
  { kind: "CallContract", contractAddress: "C...<dapp>" },
  "dapp-session",
  currentLedger + 17280, // expires in ~24 hours
  [{ kind: "Delegated", address: "G...<session-key>" }],
  policyMap
);
```

---

### `buildDeployContractOp`

Builds a `deploy_contract` operation that deploys a satellite contract from the smart account
address (the account acts as the deployer, so the new contract's address derives from the account).

```typescript
buildDeployContractOp(
  wasmHash: Uint8Array,
  salt: Uint8Array,
  constructorArgs?: xdr.ScVal[]
): xdr.Operation
```

| Parameter | Type | Description |
|---|---|---|
| `wasmHash` | `Uint8Array` | 32-byte SHA-256 WASM hash of the uploaded contract bytecode |
| `salt` | `Uint8Array` | 32-byte deployment salt; affects the resulting contract address deterministically |
| `constructorArgs` | `xdr.ScVal[]` | Optional constructor arguments to pass to the new contract's `__constructor` |

**Returns:** `xdr.Operation`

**Example:**

```typescript
const wasmHash = hexToBytes("a1b2c3...");
const salt = crypto.getRandomValues(new Uint8Array(32));

const op = client.buildDeployContractOp(wasmHash, salt);
```

---

### `getDeployedContractCount`

Queries the smart account's on-chain satellite registry for the number of contracts deployed via
`deploy_contract`. Uses `simulateTransaction` — no fee required, read-only.

```typescript
async getDeployedContractCount(sourcePublicKey: string): Promise<number>
```

| Parameter | Type | Description |
|---|---|---|
| `sourcePublicKey` | `string` | Funded Stellar public key to use as the transaction source (for simulation only) |

**Returns:** `Promise<number>` — the total count of registered satellite contracts.

**Throws:** `Error` if the RPC simulation fails or the contract returns no result.

---

### `getDeployedContract`

Fetches a single satellite contract record from the smart account's on-chain registry by index.

```typescript
async getDeployedContract(
  sourcePublicKey: string,
  index: number
): Promise<DeployedContractRecord>
```

| Parameter | Type | Description |
|---|---|---|
| `sourcePublicKey` | `string` | Funded public key used as simulation source |
| `index` | `number` | Zero-based index into the deployment registry |

**Returns:** `Promise<DeployedContractRecord>` — `{ address: string; wasmHash: Uint8Array }`

**Throws:** `Error` if simulation fails or the index is out of bounds (`Error(Contract, #4000)`).

**Example:**

```typescript
const count = await client.getDeployedContractCount(myPublicKey);
for (let i = 0; i < count; i++) {
  const record = await client.getDeployedContract(myPublicKey, i);
  console.log(`Contract ${i}: ${record.address}`);
}
```

---

## 3. `SessionPolicyClient`

Typed client for the `session-policy` Soroban contract. Reads policy state without submitting
real transactions.

**Source:** `sdk/src/policies.ts`

### Constructor

```typescript
new SessionPolicyClient(
  contractId: string,
  rpcUrl: string,
  networkPassphrase: string
)
```

| Parameter | Type | Description |
|---|---|---|
| `contractId` | `string` | Bech32m address of the deployed `session-policy` singleton |
| `rpcUrl` | `string` | Soroban RPC endpoint URL |
| `networkPassphrase` | `string` | Network passphrase |

### Properties

| Property | Type | Description |
|---|---|---|
| `contract` | `Contract` | Underlying contract instance |
| `server` | `rpc.Server` | RPC server instance |
| `networkPassphrase` | `string` | Network passphrase |

---

### `getAllowedFns`

Reads the `get_allowed_fns(context_rule_id, smart_account)` view from the session-policy contract,
returning the list of contract function names that the given context rule is permitted to call.

```typescript
async getAllowedFns(
  sourcePublicKey: string,
  contextRuleId: number,
  smartAccount: string
): Promise<string[]>
```

| Parameter | Type | Description |
|---|---|---|
| `sourcePublicKey` | `string` | Funded public key used as simulation source |
| `contextRuleId` | `number` | `u32` context rule ID on the target smart account |
| `smartAccount` | `string` | Address of the smart account that installed the policy |

**Returns:** `Promise<string[]>` — the list of permitted function name symbols.

**Throws:** `Error` with the raw simulation response if the policy is not installed for the given
(context rule, smart account) pair (`Error(Contract, #1)`).

**Example:**

```typescript
const policyClient = new SessionPolicyClient(
  "C...<session-policy>",
  "https://soroban-testnet.stellar.org",
  Networks.TESTNET
);

const fns = await policyClient.getAllowedFns(myPublicKey, 0, "C...<smart-account>");
console.log(fns); // ["transfer", "swap"]
```

---

## 4. Policy parameter encoders

Standalone functions that encode policy configuration into the `xdr.ScVal` format expected by
`buildAddContextRuleOp`'s `policies` map.

**Source:** `sdk/src/policies.ts`

---

### `encodeSessionPolicyParams`

Encodes the `SessionAccountParams` struct for the `session-policy` contract — specifically the
`allowed_fns` list of function name symbols.

```typescript
function encodeSessionPolicyParams(allowedFns: string[]): xdr.ScVal
```

| Parameter | Type | Description |
|---|---|---|
| `allowedFns` | `string[]` | Array of Soroban function name symbols to allowlist (e.g., `["transfer", "swap"]`). Must be non-empty and within the policy's maximum. |

**Returns:** `xdr.ScVal` — an `ScMap` with the key `allowed_fns` mapping to a vector of symbols.

**Throws (on-chain):** `Error(Contract, #3)` if the list is empty or exceeds the allowed
maximum. `Error(Contract, #2)` if installed on a non-`CallContract` context rule.

**Example:**

```typescript
import { encodeSessionPolicyParams } from "@hook-hasp/sdk";

const params = encodeSessionPolicyParams(["transfer", "swap", "approve"]);
const policyMap = new Map([["C...<session-policy>", params]]);
```

---

### `encodeRecipientAllowlistParams`

Encodes the `RecipientAllowlistParams` struct for a recipient-allowlist policy — the list of
permitted recipient addresses.

```typescript
function encodeRecipientAllowlistParams(allowedRecipients: string[]): xdr.ScVal
```

| Parameter | Type | Description |
|---|---|---|
| `allowedRecipients` | `string[]` | Array of Stellar account or contract addresses (`G...` or `C...`) permitted as transfer recipients |

**Returns:** `xdr.ScVal` — an `ScMap` with the key `allowed_recipients` mapping to a vector of
`Address` ScVals.

**Example:**

```typescript
import { encodeRecipientAllowlistParams } from "@hook-hasp/sdk";

const params = encodeRecipientAllowlistParams([
  "GABCD...",
  "GEFGH...",
]);
const policyMap = new Map([["C...<allowlist-policy>", params]]);
```

---

## 5. `simulateSessionPolicyCall`

Pure client-side, synchronous pre-validation of a contract call against a set of
`SessionPolicyRule` objects. No network call required. Use this to give users immediate feedback
before they sign and submit a transaction.

**Source:** `sdk/src/session-simulator.ts`

```typescript
function simulateSessionPolicyCall(
  rules: SessionPolicyRule[],
  call: SimulatedContractCall
): SessionSimulationResult
```

| Parameter | Type | Description |
|---|---|---|
| `rules` | `SessionPolicyRule[]` | Active session-policy rules fetched from the contract or cached locally |
| `call` | `SimulatedContractCall` | Description of the call to validate |

**Returns:** `SessionSimulationResult` — `{ allowed: boolean; reason?: string; matchedRuleId?: number }`

**Validation logic:**

1. Rejects `contextRuleType !== "CallContract"` with `SessionError(2)`.
2. Finds all rules whose `targetContract` matches `call.targetContract`.
3. For each matching rule, checks that it has not expired (`validUntilLedger`) and that
   `call.fnName` is in `allowedFns`.
4. Returns the first matching rule's ID on success.
5. Returns a detailed reason string on failure.

**Example:**

```typescript
import { simulateSessionPolicyCall } from "@hook-hasp/sdk";
import type { SessionPolicyRule, SimulatedContractCall } from "@hook-hasp/sdk";

const rules: SessionPolicyRule[] = [{
  smartAccount: "C...",
  contextRuleId: 0,
  allowedFns: ["transfer"],
  targetContract: "C...<token>",
  validUntilLedger: 1_000_000,
}];

const call: SimulatedContractCall = {
  targetContract: "C...<token>",
  fnName: "transfer",
  currentLedger: 500_000,
  contextRuleType: "CallContract",
};

const result = simulateSessionPolicyCall(rules, call);
// { allowed: true, matchedRuleId: 0 }
```

---

## 6. `simulateTransactionWithSessionPolicy`

Combines local session-policy rule validation with an RPC `simulateTransaction` call. The local
check runs first — only if it passes does the function make a network request. Returns whether
both validations passed and whether the RPC simulation ran.

**Source:** `sdk/src/session-simulator.ts`

```typescript
async function simulateTransactionWithSessionPolicy(
  server: rpc.Server,
  tx: Transaction,
  rules: SessionPolicyRule[],
  call: SimulatedContractCall
): Promise<SessionSimulationResult & { rpcSimulated?: boolean }>
```

| Parameter | Type | Description |
|---|---|---|
| `server` | `rpc.Server` | Soroban RPC server instance |
| `tx` | `Transaction` | Built (but not signed) Soroban transaction to simulate |
| `rules` | `SessionPolicyRule[]` | Local session-policy rules to check first |
| `call` | `SimulatedContractCall` | Call metadata for local validation |

**Returns:** `SessionSimulationResult & { rpcSimulated?: boolean }` — extends
`SessionSimulationResult` with `rpcSimulated: true` if the RPC simulation ran, `false` if the
local check failed before reaching the network.

**Example:**

```typescript
import { rpc, Transaction } from "@stellar/stellar-sdk";
import { simulateTransactionWithSessionPolicy } from "@hook-hasp/sdk";

const result = await simulateTransactionWithSessionPolicy(
  server,
  builtTx,
  rules,
  call
);

if (!result.allowed) {
  console.error("Blocked:", result.reason);
}
```

---

## 7. Core types

**Source:** `sdk/src/types.ts`

---

### `SignerType`

Discriminated union for the two signer kinds supported by the smart account.

```typescript
type SignerType =
  | { kind: "Delegated"; address: string }
  | { kind: "External"; verifier: string; keyData: Uint8Array };
```

| Variant | Fields | Description |
|---|---|---|
| `Delegated` | `address: string` | An Ed25519 Stellar key address (`G...`) that signs transactions directly via Stellar's native auth |
| `External` | `verifier: string`, `keyData: Uint8Array` | A non-Ed25519 signer verified by a stateless singleton verifier contract; `verifier` is the verifier contract address (`C...`) and `keyData` is the raw public key bytes (65-byte uncompressed SEC1 for P-256/secp256k1, or COSE-encoded for WebAuthn) |

---

### `ContextRuleType`

Discriminated union for the three authorization scope kinds.

```typescript
type ContextRuleType =
  | { kind: "Default" }
  | { kind: "CallContract"; contractAddress: string }
  | { kind: "CreateContract"; wasmHash: Uint8Array };
```

| Variant | Fields | Description |
|---|---|---|
| `Default` | — | Permits any invocation; the top-level account authorization scope |
| `CallContract` | `contractAddress: string` | Restricts authorization to calls on a specific contract address; required by `session-policy` |
| `CreateContract` | `wasmHash: Uint8Array` | Restricts authorization to deploying a contract with the given 32-byte WASM hash |

---

### `ContextRule`

Full client-side representation of a context rule as returned by RPC reads.

```typescript
interface ContextRule {
  id: number;
  contextType: ContextRuleType;
  name: string;
  signers: SignerType[];
  policies: string[];    // policy contract addresses
  validUntil?: number;   // ledger sequence, undefined = no expiry
}
```

---

### `DeployedContractRecord`

Record returned by `getDeployedContract`.

```typescript
interface DeployedContractRecord {
  address: string;      // Bech32m contract address
  wasmHash: Uint8Array; // 32-byte SHA-256 WASM hash
}
```

---

### `SessionPolicyRule`

A single session-policy rule, combining smart account context with the allowlisted function names
and optional expiry. Used as input to `simulateSessionPolicyCall`.

```typescript
interface SessionPolicyRule {
  smartAccount: string;         // smart account address
  contextRuleId: number;        // u32 context rule ID
  allowedFns: string[];         // permitted function name symbols
  targetContract: string;       // target contract address for CallContract rules
  validUntilLedger?: number;    // ledger expiry; undefined = no expiry
}
```

---

### `SimulatedContractCall`

Describes the contract call to validate in `simulateSessionPolicyCall`.

```typescript
interface SimulatedContractCall {
  targetContract: string;
  fnName: string;
  currentLedger: number;
  contextRuleType: ContextRuleType["kind"]; // "Default" | "CallContract" | "CreateContract"
}
```

---

### `SessionSimulationResult`

Result returned by `simulateSessionPolicyCall` and `simulateTransactionWithSessionPolicy`.

```typescript
interface SessionSimulationResult {
  allowed: boolean;
  reason?: string;         // human-readable rejection reason when allowed === false
  matchedRuleId?: number;  // context rule ID that permitted the call when allowed === true
}
```

---

## 8. JSON-RPC error parser

**Source:** `client/src/error-parser.ts`

The error parser translates raw Soroban JSON-RPC error strings or `Error` objects into
user-friendly messages, using the contract error code dictionary for known contract errors.

---

### `parseSorobanRpcError`

```typescript
function parseSorobanRpcError(errorInput: unknown): ParsedSorobanError
```

| Parameter | Type | Description |
|---|---|---|
| `errorInput` | `unknown` | Raw error — a `string`, `Error` instance, or any object; the function handles all three |

**Returns:** `ParsedSorobanError`

```typescript
interface ParsedSorobanError {
  code?: number;    // numeric contract error code, if present
  contract?: string;
  message: string;  // human-readable translation
  raw: string;      // original error string preserved for debugging
}
```

**Matching logic:**

1. Extracts the numeric code from `Error(Contract, #N)` patterns.
2. Looks up the code in `SOROBAN_ERROR_DICTIONARY`; falls back to a generic message if not found.
3. Matches `tx_insufficient_fee` and `tx_bad_seq` patterns regardless of contract code.
4. Returns a generic failure message for unrecognized errors.

**Example:**

```typescript
import { parseSorobanRpcError } from "@hook-hasp/sdk/client"; // or from your client build

try {
  await server.sendTransaction(signedTx);
} catch (err) {
  const parsed = parseSorobanRpcError(err);
  console.error(parsed.message); // "Session has been explicitly revoked" for #7
  if (parsed.code !== undefined) {
    console.error("Contract error code:", parsed.code);
  }
}
```

---

### `SOROBAN_ERROR_DICTIONARY`

A `Record<number, string>` mapping contract error codes to user-facing messages. Import and extend
it in your application to add project-specific error codes:

```typescript
import { SOROBAN_ERROR_DICTIONARY } from "@hook-hasp/sdk/client";

const myErrorDict = {
  ...SOROBAN_ERROR_DICTIONARY,
  200: "My custom contract error",
};
```

**Built-in codes:**

| Code | Contract | Message |
|---|---|---|
| 1 | `session-policy` | Session policy is not installed for this smart account rule |
| 2 | `session-policy` | Session policy only supports `CallContract` context rules |
| 3 | `session-policy` | `allowed_fns` list is empty or exceeds the maximum |
| 4 | `session-policy` | Contract method is not permitted by the active session policy |
| 5 | `session-policy` | Session policy is already installed for this context rule |
| 101 | `spending-limit-policy` | Spending limit exceeded for this asset |
| 102 | `spending-limit-policy` | Spending limit period has not been initialized |
| 103 | `spending-limit-policy` | Oracle price is stale or unavailable |
| 104 | `spending-limit-policy` | Token decimals or price conversion overflowed |
| 3000 | `latch-smart-account` | Context rule not found on this smart account |
| 3001 | `latch-smart-account` | Signer is not authorized for this context rule |
| 3002 | `latch-smart-account` | Context rule has expired |
| 3119 | `latch-smart-account` | Invalid WebAuthn public key length (expected ≥ 65 bytes) |
| 4000 | `latch-smart-account` | No satellite contract found at the requested index |
| 4001 | `latch-smart-account` | Deployed contract counter at maximum capacity |

---

## 9. Recipes

### Recipe 1: Counterfactual address lookup

Derive the deterministic address of a not-yet-deployed smart account without sending any
transaction. The factory's address derivation is a pure hash — same parameters always produce the
same address.

```typescript
import { Contract, nativeToScVal, Networks, rpc, TransactionBuilder } from "@stellar/stellar-sdk";

async function getCounterfactualAddress(
  factoryContractId: string,
  rpcUrl: string,
  sourcePublicKey: string,
  signerPublicKey: string,
  accountSalt: number = 0
): Promise<string> {
  const server = new rpc.Server(rpcUrl);
  const factory = new Contract(factoryContractId);
  const account = await server.getAccount(sourcePublicKey);

  const tx = new TransactionBuilder(account, {
    fee: "100",
    networkPassphrase: Networks.TESTNET,
  })
    .addOperation(
      factory.call(
        "get_account_address",
        nativeToScVal([{ Ed25519: signerPublicKey }], { type: "vec" }),
        nativeToScVal(accountSalt, { type: "u32" })
      )
    )
    .setTimeout(30)
    .build();

  const sim = await server.simulateTransaction(tx);
  if (rpc.Api.isSimulationError(sim) || !sim.result) {
    throw new Error(`Factory simulation failed: ${JSON.stringify(sim)}`);
  }

  // The factory returns the contract address as an ScVal Address
  const { scValToNative } = await import("@stellar/stellar-sdk");
  return scValToNative(sim.result.retval) as string;
}

// Usage
const address = await getCounterfactualAddress(
  "C...<factory>",
  "https://soroban-testnet.stellar.org",
  "G...<source>",
  "G...<new-signer>"
);
console.log("Will deploy to:", address);
```

---

### Recipe 2: Adding a `CallContract` rule with session policy

Set up a session key that is authorized to call only specific functions on a target dApp contract,
with a 24-hour ledger expiry.

```typescript
import {
  Keypair,
  Networks,
  rpc,
  TransactionBuilder,
} from "@stellar/stellar-sdk";
import {
  LatchSmartAccountClient,
  encodeSessionPolicyParams,
} from "@hook-hasp/sdk";

async function addSessionRule(
  smartAccountId: string,
  sessionPolicyId: string,
  targetContractId: string,
  ownerKeypair: Keypair,
  rpcUrl: string
): Promise<void> {
  const server = new rpc.Server(rpcUrl);
  const client = new LatchSmartAccountClient({
    contractId: smartAccountId,
    rpcUrl,
    networkPassphrase: Networks.TESTNET,
  });

  // Generate a fresh ephemeral session key
  const sessionKey = Keypair.random();
  console.log("Session public key:", sessionKey.publicKey());

  // Build the policy map
  const policyMap = new Map([
    [sessionPolicyId, encodeSessionPolicyParams(["transfer", "approve"])],
  ]);

  // Calculate expiry (~24 hours)
  const latestLedger = await server.getLatestLedger();
  const validUntil = latestLedger.sequence + 17280; // 17280 ledgers ≈ 24h

  // Build and submit the transaction
  const sourceAccount = await server.getAccount(ownerKeypair.publicKey());
  const tx = new TransactionBuilder(sourceAccount, {
    fee: "100000",
    networkPassphrase: Networks.TESTNET,
  })
    .addOperation(
      client.buildAddContextRuleOp(
        { kind: "CallContract", contractAddress: targetContractId },
        "dapp-session",
        validUntil,
        [{ kind: "Delegated", address: sessionKey.publicKey() }],
        policyMap
      )
    )
    .setTimeout(60)
    .build();

  const prepared = await server.prepareTransaction(tx);
  prepared.sign(ownerKeypair);
  const result = await server.sendTransaction(prepared);
  console.log("Context rule added. Tx hash:", result.hash);
}
```

---

### Recipe 3: Offline session permission pre-check

Validate a proposed call against locally cached session-policy rules before prompting the user to
sign. No network round-trip required for the check itself.

```typescript
import {
  simulateSessionPolicyCall,
  SessionPolicyClient,
} from "@hook-hasp/sdk";
import type { SessionPolicyRule } from "@hook-hasp/sdk";
import { Networks } from "@stellar/stellar-sdk";

async function checkPermissionBeforeSigning(
  sessionPolicyId: string,
  smartAccountId: string,
  contextRuleId: number,
  targetContractId: string,
  fnName: string,
  rpcUrl: string,
  sourcePublicKey: string
): Promise<boolean> {
  // Fetch the current allowed_fns from the policy contract
  const policyClient = new SessionPolicyClient(
    sessionPolicyId,
    rpcUrl,
    Networks.TESTNET
  );
  const allowedFns = await policyClient.getAllowedFns(
    sourcePublicKey,
    contextRuleId,
    smartAccountId
  );

  // Get the latest ledger for expiry checks
  const { rpc } = await import("@stellar/stellar-sdk");
  const server = new rpc.Server(rpcUrl);
  const latestLedger = await server.getLatestLedger();

  // Build a local rule object
  const rules: SessionPolicyRule[] = [{
    smartAccount: smartAccountId,
    contextRuleId,
    allowedFns,
    targetContract: targetContractId,
    // validUntilLedger omitted if no expiry — the policy returns all active rules
  }];

  const result = simulateSessionPolicyCall(rules, {
    targetContract: targetContractId,
    fnName,
    currentLedger: latestLedger.sequence,
    contextRuleType: "CallContract",
  });

  if (!result.allowed) {
    console.warn("Permission check failed:", result.reason);
  }
  return result.allowed;
}

// Usage — no signing prompts until this returns true
const ok = await checkPermissionBeforeSigning(
  "C...<session-policy>",
  "C...<smart-account>",
  0,
  "C...<token>",
  "transfer",
  "https://soroban-testnet.stellar.org",
  "G...<source>"
);
```

---

### Recipe 4: Parsing Soroban simulation errors

Convert raw RPC errors into actionable UI messages.

```typescript
import { parseSorobanRpcError } from "@hook-hasp/sdk/client";
import { rpc } from "@stellar/stellar-sdk";

async function submitWithErrorHandling(
  server: rpc.Server,
  signedTx: Parameters<rpc.Server["sendTransaction"]>[0]
): Promise<string> {
  let txHash: string;

  try {
    const sent = await server.sendTransaction(signedTx);
    txHash = sent.hash;
  } catch (err) {
    const parsed = parseSorobanRpcError(err);
    // Show to the user
    throw new Error(`Transaction failed: ${parsed.message}`);
  }

  // Poll for the result
  for (let attempt = 0; attempt < 10; attempt++) {
    await new Promise((r) => setTimeout(r, 3000));
    const status = await server.getTransaction(txHash);

    if (status.status === rpc.Api.GetTransactionStatus.SUCCESS) {
      return txHash;
    }
    if (status.status === rpc.Api.GetTransactionStatus.FAILED) {
      const rawError = JSON.stringify(status);
      const parsed = parseSorobanRpcError(rawError);
      throw new Error(`Transaction failed on-chain: ${parsed.message}`);
    }
  }

  throw new Error("Transaction confirmation timed out");
}
```

---

### Recipe 5: Multi-signer transaction assembly

Build a single transaction that is authorized by both a primary Ed25519 key and a WebAuthn passkey
(two signers in the same context rule). This pattern applies when the context rule's threshold
policy requires multiple signers.

```typescript
import {
  Keypair,
  Networks,
  rpc,
  TransactionBuilder,
  xdr,
} from "@stellar/stellar-sdk";
import { LatchSmartAccountClient } from "@hook-hasp/sdk";

async function buildMultiSignerTx(
  smartAccountId: string,
  rpcUrl: string,
  primaryKeypair: Keypair,
  webAuthnPublicKey: Uint8Array, // 65-byte uncompressed P-256 key
  webAuthnVerifierId: string,
  targetContractId: string,
  targetOperation: xdr.Operation
): Promise<void> {
  const server = new rpc.Server(rpcUrl);
  const client = new LatchSmartAccountClient({
    contractId: smartAccountId,
    rpcUrl,
    networkPassphrase: Networks.TESTNET,
  });

  const sourceAccount = await server.getAccount(primaryKeypair.publicKey());

  const tx = new TransactionBuilder(sourceAccount, {
    fee: "100000",
    networkPassphrase: Networks.TESTNET,
  })
    .addOperation(targetOperation)
    .setTimeout(60)
    .build();

  // prepareTransaction fetches simulation and assembles the footprint
  const prepared = await server.prepareTransaction(tx);

  // Primary signer signs normally
  prepared.sign(primaryKeypair);

  // WebAuthn signer: the client must supply the passkey assertion bytes
  // (authenticatorData + clientDataJSON + signature) as a Soroban auth entry
  // using the webauthn-verifier's expected sig_data format.
  // Attach the signed auth entries before submitting.
  //
  // See latch-verifiers/webauthn-verifier/src/lib.rs for the exact sig_data layout:
  //   sig_data = [authenticator_data_len (u32 LE)] || authenticator_data
  //              || [client_data_json_len (u32 LE)] || client_data_json
  //              || der_signature
  //
  // The client-side WebAuthn ceremony produces these from navigator.credentials.get().

  const result = await server.sendTransaction(prepared);
  console.log("Multi-signer tx submitted:", result.hash);
}
```

---

*For contract-level error codes and their meanings see [§8 JSON-RPC error parser](#8-json-rpc-error-parser).
For build and deployment troubleshooting see [docs/TROUBLESHOOTING_FAQ.md](TROUBLESHOOTING_FAQ.md).*
