# @agentvault/tradeagent — MVP Specification

**Autonomous DeFi Trading Agent SDK + Vault**

---

## 1. Vision & Pain Points

### Vision

Enable AI agents to **autonomously trade DeFi** (swap, arbitrage, yield optimize, rebalance) in a **safe** way, with **performance-based fees built-in**. Users delegate capital to the agent; the agent generates profit → the project earns a share (e.g. % of profit or % of volume). Win–win: user profit → project revenue.

### Pain points addressed (real 2026)

| Pain | Solution |
|------|----------|
| Users want passive yield/trading but fear risk (liquidation, bad trade, hack) | Simulate-by-default, health factor guard, max drawdown limit, scoped wallet (session key / ERC-4337). |
| LLM agents are good at reasoning but lack safe on-chain execution + risk management | SDK + vault enforce guards; agent gets tools that default to dry-run and respect user-set limits. |
| No easy tool for agents to trade with built-in fee share | On-chain vault contract collects performance / volume fees automatically; transparent and composable. |

---

## 2. Core Features (MVP scope)

MVP scope is small enough to ship in **5 days**.

### 2.1 Main actions (trading-focused)

| Action | Description |
|--------|-------------|
| **autoSwap(params)** | Find best route (Uniswap V3 + multi-hop), execute with slippage guard. |
| **yieldOptimize(asset, amount)** | Automatically lend → borrow → loop leverage on Aave, or farm Yearn-like pools (using price oracles). |
| **arbitrageDetectAndExecute()** | Scan price diff across Uniswap / Pancake / Base DEX → flashloan from Aave → execute if profit &gt; threshold. |
| **rebalancePortfolio(targetAllocations)** | Auto swap to maintain target ratio (e.g. 50% ETH, 30% stable, 20% alt). |

### 2.2 Safety & agent-friendly

- **Simulate mode by default** — dry-run + estimate profit/loss before any live tx.
- **Health factor guard** — no borrow/rebalance that would push health factor below user threshold.
- **Max drawdown limit** — user sets max loss (e.g. 10%); agent cannot exceed it.
- **Scoped wallet** — session key or ERC-4337 so the agent can only trade within user-defined limits.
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

## 3. Comparison: Old vs New

| Aspect | @agentvault/defi (old) | @agentvault/tradeagent (new) |
|--------|-------------------------|------------------------------|
| **Pain solved** | Basic integration | Passive profit + real automation with safety |
| **Revenue model** | Consulting / SaaS (slow) | Performance fee + volume cut (scales with profit) |
| **Moat** | Skill file + simulate | On-chain vault + fee share + risk guards |
| **Adoption** | Dev / agent builder | Traders / users who want passive yield |
| **Contest fit** | Good (execution layer) | Strong (AgentFi / DeFAI hot 2026) |
| **Revenue potential 2026** | Low–medium | High (e.g. Bankr $3.7M fee/8 days, Virtuals $10M+ run rate) |

---

## 4. Scope (MVP)

### In scope

| Area | Detail |
|------|--------|
| **Trading actions** | autoSwap (best route + slippage), yieldOptimize (lend/borrow/loop or farm), arbitrageDetectAndExecute (flashloan + DEX diff), rebalancePortfolio (target allocations) |
| **Safety** | Simulate default, health factor guard, max drawdown (user-set), scoped wallet (session key / ERC-4337), audit log + report |
| **Vault** | On-chain vault contract that collects performance fee (e.g. 15% of profit on withdraw/claim), optional volume fee |
| **SDK** | TypeScript SDK for agent: actions above + risk params; viem; chain presets (Base, Arbitrum for low fee) |
| **Agent tooling** | LangGraph / OpenAI / Vercel AI SDK tool schemas; SKILL.md + demo agent |

### Out of scope (MVP)

- Full multi-chain deployment (focus Base/Arbitrum first)
- Custom Yearn-style strategies beyond Aave loop + simple farm
- Fiat on/off ramp; compliance/KYC (post-MVP)

---

## 5. Protocols & Technical Hooks

### 5.1 Uniswap V3 (and DEXs for arb)

- **autoSwap:** QuoterV2 + SwapRouter (or Universal Router); multi-hop up to N hops; slippage guard.
- **arbitrageDetectAndExecute:** Quote Uniswap vs Pancake vs Base DEX; compare with Aave flashloan cost; execute if net profit &gt; threshold.
- **rebalancePortfolio:** Repeated swap calls toward target weights (or batch via router if available).

### 5.2 Aave V3

- **yieldOptimize:** Supply → borrow → swap → supply (loop leverage); or supply only and track APY (oracle prices).
- **arbitrageDetectAndExecute:** Use Aave flashloan; repay in same tx after arb.
- Health factor read before/after; enforce user min health factor.

### 5.3 Vault contract

- Holds user deposits; agent operates within vault allowance/scope.
- On withdraw or yield claim: deduct performance fee (e.g. 15%) to treasury.
- Optional: per-trade volume fee sent to treasury.
- Upgrade path: management fee (time-based AUM %) in later version.

---

## 6. API Surface (high level)

### 6.1 Entry point

- **Class:** `TradeAgent` or `AgentVaultClient`
- **Constructor:** `new TradeAgent(vaultAddress, walletClient, options?)`
  - `vaultAddress`: on-chain vault the agent is allowed to use.
  - `walletClient`: viem (or compatible) with account + chain.
  - `options`: risk limits (maxDrawdown, minHealthFactor), simulate (default true), chain preset.

### 6.2 Main methods

| Method | Purpose |
|--------|--------|
| `autoSwap(params)` | Best route swap with slippage guard; returns tx or simulation result. |
| `yieldOptimize(asset, amount)` | Lend/borrow/loop or farm; returns tx or simulation + estimated APY. |
| `arbitrageDetectAndExecute(threshold?)` | Scan, flashloan, execute if profit &gt; threshold; returns tx or simulation. |
| `rebalancePortfolio(targetAllocations)` | Rebalance to target weights; returns tx or simulation. |
| `getReport()` | Audit log: PnL, trade history, current positions. |

### 6.3 Safety & config

- `options.simulate` — default true (dry-run).
- `options.maxDrawdown` — e.g. 0.10 (10%); agent must not exceed.
- `options.minHealthFactor` — e.g. 1.5; no borrow below this.
- Scoped wallet: vault only allows operations from registered agent/session key or ERC-4337 module.

---

## 7. Security & Constraints

- **No raw private keys** in SDK or docs; use viem Account or secure signer / session key.
- **Simulate first** for every new strategy or param change.
- **Vault** is the only entry point for user funds; agent cannot move funds outside vault rules.
- **Audit log** must be append-only and verifiable (on-chain events or signed receipts).

---

## 8. Deliverables & Acceptance

### 8.1 Package

- [ ] npm package `@agentvault/tradeagent` (publishable or private).
- [ ] Exports: `TradeAgent` (or `AgentVaultClient`), param types, vault ABI, errors.

### 8.2 Functionality (Phase 1)

- [ ] `autoSwap(params)` — best route (Uniswap V3 + multi-hop), slippage guard, simulate default.
- [ ] `yieldOptimize(asset, amount)` — Aave lend → borrow → loop (or simple supply); simulate + estimated APY.
- [ ] Basic **vault contract** (e.g. Base/Arbitrum): deposit, withdraw, performance fee 15% on profit.

### 8.3 Functionality (Phase 2)

- [ ] `arbitrageDetectAndExecute(threshold?)` — DEX price diff + Aave flashloan; execute if profit &gt; threshold.
- [ ] `rebalancePortfolio(targetAllocations)` — rebalance to target weights.
- [ ] LangGraph (or equivalent) tool schema for all actions.

### 8.4 Safety & agent

- [ ] Simulate mode default; health factor guard; max drawdown check (user-set).
- [ ] Scoped wallet / session key or ERC-4337 integration point.
- [ ] Audit log + `getReport()` (PnL, trade history).

### 8.5 Skill & demo (Phase 3)

- [ ] SKILL.md (advanced): when to use, install, risk params, few-shot prompts.
- [ ] Demo agent example: e.g. "Optimize yield for 1000 USDC on Base, max 10% drawdown."

### 8.6 Docs

- [ ] README: vision, pain points, features, install, Quick Start, vault + fee model, roadmap.
- [ ] This spec aligned with README.

---

## 9. Roadmap (MVP in 5 days)

| Day | Content |
|-----|---------|
| **Day 1** | SDK core + **vault contract** (deposit, withdraw, 15% profit fee); deploy on Base. |
| **Day 2** | **autoSwap** + **yieldOptimize**; simulate default; health factor guard. |
| **Day 3** | **arbitrageDetectAndExecute** (or rebalancePortfolio); **getReport()** / audit log. |
| **Day 4** | LangGraph / OpenAI / Vercel AI SDK **tool schema** export. |
| **Day 5** | **SKILL.md** + **demo agent** + docs; publish vault (testnet free, mainnet fees on). |

---

## 10. References

- Uniswap V3: SwapRouter02, QuoterV2
- Aave V3: Pool, flashloan
- viem: WalletClient, chains
- ERC-4337: account abstraction for scoped agent wallets
