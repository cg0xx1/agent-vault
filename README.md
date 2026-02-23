# @agentvault/tradeagent

**Autonomous DeFi Trading Agent SDK + Vault**

---

AI agents **autonomously trade DeFi** in a **safe** way, with **performance-based fees built-in**. Users delegate capital → agent generates profit → project earns a share. Win–win.

---

## Vision

- **Passive yield/trading** without constant monitoring — agent runs within user-defined risk limits.
- **Safe execution** — simulate by default, health factor guard, max drawdown, **operator whitelist** (MVP); session key / ERC-4337 post-MVP.
- **Revenue on-chain** — vault contract collects performance fee (e.g. 15% of profit at withdraw/claim); transparent and scalable.

---

## Pain points (2026)

| Pain | How we address it |
|------|--------------------|
| Users want yield but fear liquidation / bad trades / hacks | Simulate default, health factor guard, max drawdown, **operator whitelist**, audit log. |
| LLM agents reason well but lack safe on-chain execution | SDK + vault enforce guards; tools default to dry-run and respect limits. |
| No simple “agent trades, project gets a cut” | On-chain vault deducts fees automatically (profit % + optional volume %). |

---

## Execution flow

**Backend receives request** → **builds transaction** (encode call through our fee contract so fee is taken on-chain) → **returns encoded tx** → **agent signs and broadcasts**. No user funds or private keys on the backend; fee is taken by the contract when the tx is executed.

---

## Core features (MVP — 5 days)

**Scope:** 1 required action + 1 optional.

### Trading actions

- **autoSwap(params)** — **[Required]** Best route (Uniswap V3 + multi-hop), slippage guard.
- **yieldOptimize(asset, amount)** — **[Optional, pick one]** Lend → borrow → loop on Aave (or supply).
- **rebalancePortfolio(targetAllocations)** — **[Optional, pick one]** Auto swap to target ratio (e.g. 50% ETH, 30% stable, 20% alt).
- **arbitrageDetectAndExecute()** — Post-MVP.

### Safety & agent-friendly

- **Simulate by default** — dry-run + profit/loss estimate before live tx.
- **Health factor guard** — no borrow that would push health below user threshold.
- **Max drawdown** — user sets max loss (e.g. 10%); agent cannot exceed.
- **Operator whitelist (MVP)** — vault only allows calls from registered operator; session key / ERC-4337 post-MVP.
- **Audit log + report** — PnL, trade history, exportable.

### Business model (built-in)

| Fee | Description |
|-----|-------------|
| **Performance fee** | 10–20% of agent-generated profit (vault deducts on withdraw/claim). |
| **Management fee** | 0.5–2% AUM/year (by tier). |
| **Volume fee** | 0.01–0.05% per trade (Pionex-style). |
| **SDK** | MIT; revenue comes from the **on-chain vault**, not the SDK. |
| **Post-MVP** | SaaS dashboard ($29–299/mo) — monitor agents, set risk params. |

---

## Installation

```bash
npm install @agentvault/tradeagent viem
```

---

## Quick start

```typescript
import { TradeAgent } from '@agentvault/tradeagent';
import { createWalletClient, http } from 'viem';
import { base } from 'viem/chains';

const walletClient = createWalletClient({
  chain: base,
  transport: http('https://mainnet.base.org'),
  account: yourAccount,
});

const agent = new TradeAgent(VAULT_ADDRESS, walletClient, {
  simulate: true,        // default: dry-run first
  maxDrawdown: 0.10,    // 10% max loss
  minHealthFactor: 1.5,
});

// Auto swap with best route
const swapResult = await agent.autoSwap({
  fromToken: USDC,
  toToken: WETH,
  amount: 1000_000000n,
  maxSlippagePercent: 0.5,
});

// Yield optimize: lend + optional loop on Aave
const yieldResult = await agent.yieldOptimize({
  asset: USDC,
  amount: 5000_000000n,
});

// Report: PnL + trade history
const report = await agent.getReport();
console.log(report.pnl, report.trades);
```

---

## Roadmap (MVP in 5 days)

| Day | Content |
|-----|---------|
| **Day 1** | SDK core + vault (fee treasury, 15% profit fee, **operator whitelist**; no user deposit custody); deploy on Base. |
| **Day 2** | **autoSwap** + one optional (yieldOptimize or rebalance); simulate default; health factor guard. |
| **Day 3** | getReport() / audit log; finish optional action. |
| **Day 4** | LangGraph / OpenAI / Vercel AI SDK tool schema. |
| **Day 5** | SKILL.md + demo agent + docs; publish vault (testnet free, mainnet fees). |

**Monetize early:** Testnet free; mainnet: performance fee on.

---

## Comparison: execution SDK vs trading agent + vault

| Aspect | Execution SDK (e.g. defi-only) | @agentvault/tradeagent |
|--------|--------------------------------|-------------------------|
| Value | Basic swap/lend/borrow | Passive profit + automation + safety |
| Revenue | Consulting / SaaS | Performance + volume fee (scales with profit) |
| Moat | Skill file + simulate | On-chain vault + fee share + risk guards |
| Fit for AgentFi/DeFAI 2026 | Good | Strong |

---

## Security

- Never pass raw private keys; use viem Account or secure signer.
- Vault restricts execution to **whitelisted operator(s)** (MVP).
- Always run with `simulate: true` first for new strategies.
- Vault does not hold user funds; user funds stay in wallet or DeFi positions. Agent operates via user-approved txs; vault only receives fees.
- Audit log is append-only and verifiable.

---

## License

MIT (SDK). Vault contract may have separate license; fees are on-chain and transparent.

**Build autonomous, safe DeFi agents that earn for users and for the project.**
