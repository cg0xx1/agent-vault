# @agentvault/tradeagent — MVP Specification

**Autonomous DeFi Trading Agent SDK + Vault**

---

## 1. Vision & Pain Points

### Vision

Enable AI agents to **autonomously trade DeFi** (swap, arbitrage, yield optimize, rebalance) in a **safe** way, with **performance-based fees built-in**. Users delegate capital to the agent; the agent generates profit → the project earns a share (e.g. % of profit or % of volume). Win–win: user profit → project revenue.

### Pain points addressed (real 2026)

| Pain | Solution |
|------|----------|
| Users want passive yield/trading but fear risk (liquidation, bad trade, hack) | Simulate-by-default, health factor guard, max drawdown limit, **operator whitelist** (MVP); session key / ERC-4337 post-MVP. |
| LLM agents are good at reasoning but lack safe on-chain execution + risk management | SDK + vault enforce guards; agent gets tools that default to dry-run and respect user-set limits. |
| No easy tool for agents to trade with built-in fee share | On-chain vault contract collects performance / volume fees automatically; transparent and composable. |

---

## 2. Core Features (MVP scope)

MVP scope is small enough to ship in **5 days**: **1 main action + 1 optional**.

### 2.1 Main actions (trading-focused)

| Action | MVP role | Description |
|--------|----------|-------------|
| **autoSwap(params)** | **Required** | Find best route (Uniswap V3 + multi-hop), execute with slippage guard. |
| **yieldOptimize(asset, amount)** | **Optional (pick one)** | Lend → borrow → loop on Aave (or simple supply); APY estimate. |
| **rebalancePortfolio(targetAllocations)** | **Optional (pick one)** | Auto swap to maintain target ratio (e.g. 50% ETH, 30% stable, 20% alt). |
| **arbitrageDetectAndExecute()** | **Post-MVP** | Scan price diff → Aave flashloan → execute if profit &gt; threshold. |

Within 5 days: ship **autoSwap** + **one of** yieldOptimize or rebalancePortfolio (depending on time).

### 2.2 Safety & agent-friendly

- **Simulate mode by default** — dry-run + estimate profit/loss before any live tx.
- **Health factor guard** — no borrow/rebalance that would push health factor below user threshold.
- **Max drawdown limit** — user sets max loss (e.g. 10%); agent cannot exceed it.
- **Operator whitelist (MVP)** — vault only accepts calls from whitelisted operator address(es); no raw keys; agent uses registered wallet. (Session key / ERC-4337 → post-MVP.)
- **Audit log + report** — profit/loss, trade history, exportable for users and auditors.

### 2.3 Business model (built-in — key differentiator)

| Fee type | Range | How it works |
|----------|--------|--------------|
| **Performance fee** | 10–20% of agent-generated profit | Smart contract automatically deducts on withdraw or yield claim. |
| **Management fee** | 0.5–2% AUM/year (by tier) | Accrued over time on assets under management. |
| **Volume fee** | 0.01–0.05% per trade | Charged on each trade the agent executes (Pionex-style). |
| **Core SDK** | MIT | Free to use; vault contract (on-chain) collects fees → revenue is on-chain and transparent. |
| **Post-MVP** | SaaS dashboard | Monitor agent performance, set risk params; subscription $29–299/mo. |

---
---

## 3. Scope (MVP)

### In scope

| Area | Detail |
|------|--------|
| **Trading actions** | **autoSwap** (best route + slippage) required; **one of**: yieldOptimize (lend/borrow/loop) or rebalancePortfolio (target allocations). Arbitrage → post-MVP. |
| **Safety** | Simulate default, health factor guard, max drawdown (user-set), **operator whitelist** (vault only allows calls from registered operator), audit log + report |
| **Vault** | On-chain fee treasury (no user deposit custody): **performance fee 15%** on profit at user withdraw/claim; operator whitelist. Volume fee optional / post-MVP. |
| **SDK** | TypeScript SDK: TradeAgent/AgentVaultClient, autoSwap (+ 1 optional action), risk params; viem; chain presets (Base, Arbitrum) |
| **Agent tooling** | LangGraph / OpenAI / Vercel AI SDK tool schema for in-scope actions; SKILL.md + demo agent |

### Out of scope (MVP)

- Full multi-chain deployment (focus Base/Arbitrum first)
- Custom Yearn-style strategies beyond Aave loop + simple farm
- Fiat on/off ramp; compliance/KYC (post-MVP)

---

## 4. Protocols & Technical Hooks

### 4.1 Uniswap V3 (and DEXs for arb)

- **autoSwap:** QuoterV2 + SwapRouter (or Universal Router); multi-hop up to N hops; slippage guard.
- **arbitrageDetectAndExecute:** Quote Uniswap vs Pancake vs Base DEX; compare with Aave flashloan cost; execute if net profit &gt; threshold.
- **rebalancePortfolio:** Repeated swap calls toward target weights (or batch via router if available).

### 4.2 Aave V3

- **yieldOptimize:** Supply → borrow → swap → supply (loop leverage); or supply only and track APY (oracle prices).
- **arbitrageDetectAndExecute:** Use Aave flashloan; repay in same tx after arb.
- Health factor read before/after; enforce user min health factor.

### 4.3 Fee contract (treasury)

- **Does not hold user deposits.** User funds stay in the user’s wallet or in DeFi positions; every fee-eligible action goes **through our contract** so the contract can take a fee and forward the rest of the logic.
- Contract acts as **fee router + treasury**: user/agent calls our contract (e.g. `swap(...)`); contract executes the underlying action (swap, lend, etc.) and deducts fee to treasury. Only **whitelisted operator(s)** can be the transaction sender (or the contract checks caller).
- Optional/post-MVP: per-trade volume fee, management fee (time-based AUM %).

### 4.4 Execution flow (request → encode → sign → broadcast)

1. **Backend receives request** — e.g. `autoSwap({ fromToken, toToken, amount, maxSlippage })` or `yieldOptimize({ asset, amount })`.
2. **Backend builds transaction** — encodes a call **through our fee contract** (so the contract is in the path and can take fee): e.g. encode `FeeContract.swap(...)` which internally calls Uniswap/Aave and sends fee to treasury.
3. **Backend returns encoded transaction** — ready-to-sign payload (e.g. `{ to, data, value, gasLimit }` or raw `0x...`).
4. **Agent signs and broadcasts** — agent (or user) signs the encoded tx with their wallet and broadcasts; no private keys on the backend.

So: **backend = tx builder (encode via our contract); agent = signer + broadcaster.** Funds never touch the backend; the fee is taken on-chain by our contract when the tx is executed.

---

## 5. API Surface (high level)

### 5.1 Entry point

- **Class:** `TradeAgent` or `AgentVaultClient`
- **Constructor:** `new TradeAgent(feeContractAddress, walletClient, options?)` or `new TradeAgent(backendUrl, walletClient, options?)` when using backend to build txs.
  - `feeContractAddress` / backend: on-chain fee contract address, or backend base URL that builds encoded txs (request → encode via our contract → return encoded tx).
  - `walletClient`: viem (or compatible) with account + chain; used by the agent to **sign and broadcast** the encoded tx returned by the backend.
  - `options`: risk limits (maxDrawdown, minHealthFactor), simulate (default true), chain preset.

### 5.2 Main methods

**Backend flow:** request → backend builds encoded tx (call through our fee contract) → returns encoded tx → agent signs and broadcasts. Backend never sees private keys.

| Method | Purpose |
|--------|--------|
| `autoSwap(params)` | Backend returns encoded tx (swap via fee contract); agent signs and broadcasts. **(MVP)** |
| `yieldOptimize(asset, amount)` | Backend returns encoded tx (lend/borrow via fee contract); agent signs and broadcasts. **(MVP optional)** |
| `rebalancePortfolio(targetAllocations)` | Backend returns encoded tx (rebalance via fee contract); agent signs and broadcasts. **(MVP optional)** |
| `arbitrageDetectAndExecute(threshold?)` | Scan, flashloan, execute if profit &gt; threshold. **(Post-MVP)** |
| `getReport()` | Audit log: PnL, trade history, current positions. **(MVP)** |

### 5.3 Safety & config

- `options.simulate` — default true (dry-run).
- `options.maxDrawdown` — e.g. 0.10 (10%); agent must not exceed.
- `options.minHealthFactor` — e.g. 1.5; no borrow below this.
- **Operator whitelist (MVP):** vault only allows operations from whitelisted operator address(es). Session key / ERC-4337 in later version.

---

## 6. Security & Constraints

- **No raw private keys** in SDK or docs; use viem Account or secure signer.
- **Operator whitelist:** vault restricts execution to registered operator(s); no arbitrary EOA can call vault actions.
- **Simulate first** for every new strategy or param change.
- **No custody:** user funds remain in user wallet or in DeFi positions; vault does not hold them. Agent moves funds only via user-approved transactions; vault only receives fees.
- **Audit log** must be append-only and verifiable (on-chain events or signed receipts).

---

## 7. Deliverables & Acceptance

### 7.1 Package

- [ ] npm package `@agentvault/tradeagent` (publishable or private).
- [ ] Exports: `TradeAgent` (or `AgentVaultClient`), param types, vault ABI, errors.

### 7.2 Functionality (Phase 1 — must ship)

- [ ] **Vault contract** (Base/Arbitrum): fee treasury (no user deposit custody); performance fee 15% on profit at withdraw/claim; **operator whitelist** (only whitelisted operator can execute fee-eligible flows).
- [ ] `autoSwap(params)` — best route (Uniswap V3 + multi-hop), slippage guard, simulate default.

### 7.3 Functionality (Phase 2 — one optional + tool schema)

- [ ] **One of:** `yieldOptimize(asset, amount)` (Aave lend/borrow/loop or supply) **or** `rebalancePortfolio(targetAllocations)`.
- [ ] LangGraph (or equivalent) tool schema for in-scope actions.
- [ ] **Post-MVP:** `arbitrageDetectAndExecute(threshold?)`.

### 7.4 Safety & agent

- [ ] Simulate mode default; health factor guard; max drawdown check (user-set).
- [ ] **Operator whitelist:** vault only allows execution from registered operator address (MVP); session key / ERC-4337 later.
- [ ] Audit log + `getReport()` (PnL, trade history).

### 7.5 Skill & demo (Phase 3)

- [ ] SKILL.md (advanced): when to use, install, risk params, few-shot prompts.
- [ ] Demo agent example: e.g. "Optimize yield for 1000 USDC on Base, max 10% drawdown."

### 7.6 Docs

- [ ] README: vision, pain points, features, install, Quick Start, vault + fee model, roadmap.
- [ ] This spec aligned with README.

---

## 8. Roadmap (MVP in 5 days)

| Day | Content |
|-----|---------|
| **Day 1** | SDK core + **vault contract** (fee treasury, 15% profit fee on withdraw/claim, **operator whitelist**; no user deposit custody); deploy on Base. |
| **Day 2** | **autoSwap** (required) + **one optional:** yieldOptimize or rebalancePortfolio; simulate default; health factor guard. |
| **Day 3** | **getReport()** / audit log; finish optional action if not done. |
| **Day 4** | LangGraph / OpenAI / Vercel AI SDK **tool schema** for in-scope actions. |
| **Day 5** | **SKILL.md** + **demo agent** + docs; publish vault (testnet free, mainnet fees on). |

---

## 9. References

- Uniswap V3: SwapRouter02, QuoterV2
- Aave V3: Pool, flashloan
- viem: WalletClient, chains
- ERC-4337: account abstraction for scoped agent wallets
