# @agentvault/tradeagent — Roadmap

**Autonomous DeFi Trading Agent SDK + Vault**

---

## MVP — Complete in 5 days

### Day 1 — SDK core + vault contract

| Goal | Tasks |
|------|--------|
| **SDK core** | `TradeAgent` (or `AgentVaultClient`) with viem; chain presets (Base, Arbitrum). |
| **Vault contract** | Deposit, withdraw, agent-operated; **performance fee 15%** on profit at withdraw/claim. Deploy on Base Sepolia or Base mainnet (low gas). |

**Exit:** Repo builds; vault deployed; SDK can connect to vault.

---

### Day 2 — autoSwap + yieldOptimize

| Goal | Tasks |
|------|--------|
| **autoSwap** | Best route (Uniswap V3 + multi-hop via QuoterV2/SwapRouter); slippage guard; **simulate default**. |
| **yieldOptimize** | Aave: lend → borrow → loop (or simple supply); APY estimate; **simulate default**. |
| **Safety** | Simulate mode default; health factor read before/after borrow; optional max drawdown check. |

**Exit:** User can deposit; agent can autoSwap and yieldOptimize (dry-run and live); fee goes to vault treasury.

---

### Day 3 — Arbitrage or rebalance + audit log

| Goal | Tasks |
|------|--------|
| **arbitrageDetectAndExecute** | Scan price diff (Uniswap vs one other DEX); Aave flashloan; execute if profit &gt; threshold; simulate first. *Or* ship **rebalancePortfolio** only if time is tight. |
| **Audit log + getReport()** | `getReport()`: PnL, trade history, current positions; append-only. |

**Exit:** At least one of arb or rebalance; users can see PnL and history.

---

### Day 4 — Agent tool schema

| Goal | Tasks |
|------|--------|
| **LangGraph / tool schema** | Export tools for LangGraph (or OpenAI / Vercel AI SDK): autoSwap, yieldOptimize, arb/rebalance with correct params and descriptions. |

**Exit:** LLM agent can call trading actions via standard tool-calling.

---

### Day 5 — Skill + demo + ship

| Goal | Tasks |
|------|--------|
| **SKILL.md** | When to use, install, risk params (maxDrawdown, minHealthFactor), few-shot prompts, integration one-liners. |
| **Demo agent** | Example: *"Optimize yield for 1000 USDC on Base, max 10% drawdown"* — simulate then live (testnet or mainnet). |
| **Docs + monetize** | README/landing updated; **testnet free**; **mainnet**: performance + volume fee on. Publish vault on Base/Arbitrum. |

**Exit:** MVP complete; public vault; docs and demo ready; revenue when users deposit and agent profits.

---

## Monetize early (tactics)

- **Testnet:** Free to use; no fee or reduced fee so builders and judges can try.
- **Mainnet:** Turn on performance fee (e.g. 15%) and optional volume fee (e.g. 0.02%) when withdrawing or claiming.
- **Chains:** Base and Arbitrum first (low gas, high L2 activity).
- **Post-MVP:** SaaS dashboard ($29–299/mo) for monitoring agent performance, setting risk params, viewing reports.

---

## Post-MVP (backlog)

- Management fee (0.5–2% AUM/year) in vault.
- More chains (Ethereum L1, other L2s).
- Scoped wallet (session key / ERC-4337) for “agent can only trade X% of vault”.
- Yearn-style strategies beyond Aave loop.
- Fiat ramp / compliance (KYC) if needed for broader users.
