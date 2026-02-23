# @agentvault/defi — MVP Specification

## 1. Overview

**Package:** `@agentvault/defi`  
**Version:** v0.1 (MVP)  
**Goal:** Type-safe, unified TypeScript SDK for core DeFi actions on Uniswap V3 and Aave V3, with an agent skill file for fast AI-agent onboarding.

### Objectives

- Single, predictable API for swap (Uniswap V3) and lend/borrow (Aave V3)
- Reliable, auditable, small surface area for fast iteration
- Agent-friendly: bundled skill file so AI agents can install and use the SDK quickly

### Business model (direction)

- **Core SDK:** MIT-licensed; free to use and embed. Priority is adoption by agents, bots, and integrators.
- **Monetization options (post-MVP):**  
  - **Support / consulting** — paid support, integration help, or custom chain/protocol work.  
  - **Managed / SaaS layer** — hosted API or dashboard that uses this SDK (e.g. key management, monitoring, rate limits).  
  - **Enterprise** — commercial license or SLA for teams that need guarantees or indemnification.  
- **No protocol fees:** The SDK does not take a cut of swaps or Aave activity; it only simplifies integration. Revenue, if any, comes from services around the SDK, not from user transactions.

---

## 2. Scope

### In scope (MVP)

| Area | Detail |
|------|--------|
| **Uniswap V3** | Single action: `swap(fromToken, toToken, amount)` with slippage and deadline |
| **Aave V3** | Two actions: `lend(asset, amount)` and `borrow(asset, amount)` |
| **Wallet** | viem `WalletClient` (recommended) or ethers-compatible signer |
| **Chains** | Chain-agnostic; caller supplies client (e.g. Base, Ethereum, Arbitrum, Polygon) |
| **Agent skill file** | Bundled `SKILL.md` (or equivalent) for when to use, install, and quick usage examples |

### Out of scope (MVP)

- Uniswap V4, multi-hop routing, or aggregation
- Aave: withdraw, repay (planned for post-MVP)
- Native gas estimation helpers (roadmap)
- Protocol-specific admin or governance actions

---

## 3. Protocols & Actions

### 3.1 Uniswap V3 — Swap

- **Action:** Swap an exact amount of one ERC-20 for another.
- **Key contracts:** SwapRouter02, QuoterV2 (for quote/simulation), Universal Router if needed.
- **Behavior:**
  - Resolve pool/route (single-hop in MVP).
  - Quote via QuoterV2 when `simulate: true` or to compute min out.
  - Handle ERC-20 approval for `fromToken` when needed.
  - Enforce `maxSlippagePercent` and `deadlineMinutes`.

### 3.2 Aave V3 — Lend (Supply)

- **Action:** Supply an asset to the Aave V3 pool (lend).
- **Contract:** Aave V3 Pool.
- **Behavior:**
  - Approve asset to pool when needed.
  - `supply(asset, amount, onBehalfOf?, referralCode?)`.
  - Optional: set as collateral (`useAsCollateral`).

### 3.3 Aave V3 — Borrow

- **Action:** Borrow an asset from Aave V3 (caller must have collateral).
- **Contract:** Aave V3 Pool.
- **Behavior:**
  - `borrow(asset, amount, interestRateMode, referralCode?, onBehalfOf?)`.
  - Support `variable` and `stable` interest rate modes.

---

## 4. API Surface

### 4.1 Entry point

- **Class:** `DeFiActions`
- **Constructor:** `new DeFiActions(walletClient, options?)`
  - `walletClient`: viem `WalletClient` (or compatible) with `account` and `chain`.
  - `options`: optional defaults (see 4.4).

### 4.2 Methods

| Method | Purpose |
|--------|--------|
| `swap(params: SwapParams)` | Uniswap V3 swap |
| `lend(params: LendParams)` | Aave V3 supply |
| `borrow(params: BorrowParams)` | Aave V3 borrow |

### 4.3 Parameter interfaces

**SwapParams**

- `fromToken`: `0x${string}` (required)
- `toToken`: `0x${string}` (required)
- `amount`: `bigint` (required)
- `maxSlippagePercent?`: number (default e.g. 0.5)
- `deadlineMinutes?`: number (default e.g. 20)
- `simulate?`: boolean (default false)

**LendParams**

- `asset`: `0x${string}` (required)
- `amount`: `bigint` (required)
- `useAsCollateral?`: boolean (default true)
- `simulate?`: boolean (default false)

**BorrowParams**

- `asset`: `0x${string}` (required)
- `amount`: `bigint` (required)
- `interestRateMode?`: `'variable' | 'stable'` (default `'variable'`)
- `simulate?`: boolean (default false)

### 4.4 Configuration (optional)

- `defaultSlippagePercent`: number
- `defaultDeadlineMinutes`: number
- `simulation`: boolean (global dry-run)

### 4.5 Return types

- Swap: transaction hash (or simulation result when `simulate: true`).
- Lend / Borrow: transaction hash (or simulation result when `simulate: true`).
- Exact types to be defined in implementation (e.g. `{ hash: \`0x${string}\` }` or `SimulateResult`).

---

## 5. Non-Functional Requirements

### 5.1 Token approval

- SDK MUST handle ERC-20 approvals when required (Uniswap swap, Aave supply).
- Approval flow must be safe (allowance check, then approve if needed).

### 5.2 Slippage & deadline

- Swap MUST enforce `maxSlippagePercent` (or equivalent min amount out).
- Swap MUST use a deadline (block timestamp or equivalent) from `deadlineMinutes`.

### 5.3 Simulation

- When `simulate: true` (or global `simulation: true`), MUST NOT send a real transaction; SHOULD use static call / estimate or protocol quote only.

### 5.4 Errors

- Normalized, typed errors where possible, e.g.:
  - `SlippageExceededError`
  - `InsufficientCollateralError`
  - Generic RPC/contract errors wrapped or documented.

### 5.5 TypeScript

- Full TypeScript support; strict interfaces; export all public types (params, config, errors).

### 5.6 Dependencies

- viem as recommended peer; ethers support optional (adapter or documented compatibility).

---

## 6. Agent Skill File

### 6.1 Deliverable

- A **skill file** (e.g. `SKILL.md`) MUST be bundled with the package so AI agents can install and use the SDK quickly (e.g. via Cursor/IDE skills).

### 6.2 Content requirements

The skill file MUST include:

1. **When to use**  
   Swap tokens (Uniswap V3), supply to Aave V3, or borrow from Aave V3; DeFi automation and agent workflows.

2. **Install**  
   - Command: `npm install @agentvault/defi viem`
   - How to wire a wallet client (viem `createWalletClient`, chain, transport, account).

3. **Quick usage**  
   - Copy-paste examples for:
     - `swap(...)` with safe defaults (e.g. `simulate: true`, slippage, deadline).
     - `lend(...)` and `borrow(...)` with safe defaults.

4. **Safety**  
   - Prefer `simulate: true` for testing; never hardcode private keys; check health factor before borrowing.

### 6.3 Placement

- File name: `SKILL.md` (or equivalent per skill system).
- Location: package root or documented path so agents can discover it (e.g. `package.json` exports or README link).

---

## 7. Security & Constraints

- **Signer:** Never require or document passing raw private keys; use viem Account or secure signer.
- **Simulation:** Recommend testing with `simulate: true` first.
- **Borrowing:** Callers should check health factor / collateral before borrowing; SDK may document but is not required to enforce in MVP.
- **Production:** Recommend try-catch and retry logic around all actions.

---

## 8. Deliverables & Acceptance

### 8.1 Package

- [ ] npm package `@agentvault/defi` (publishable or private).
- [ ] Exports: `DeFiActions`, param types, config type, and documented errors.

### 8.2 Functionality

- [ ] `swap()` on Uniswap V3 with approval, slippage, deadline, and simulation.
- [ ] `lend()` on Aave V3 with approval and optional collateral flag.
- [ ] `borrow()` on Aave V3 with variable/stable rate.

### 8.3 Agent skill file

- [ ] `SKILL.md` (or equivalent) included in package.
- [ ] When to use, install steps, and quick usage examples (swap, lend, borrow) with safe defaults.

### 8.4 Docs

- [ ] README with installation, Quick Start, method signatures, configuration, security notes, roadmap.
- [ ] This spec file (`spec.md`) complete and aligned with README.

---

## 9. References

- README: project `README.md`
- Uniswap V3: SwapRouter02, QuoterV2
- Aave V3: Pool contract (supply, borrow)
- viem: WalletClient, chains, http transport
