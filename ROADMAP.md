# @agentvault/tradeagent — Roadmap

**Autonomous DeFi Trading Agent SDK + Vault**

---

## MVP — Complete in 5 days

### Day 1 — SDK core + treasury contract

| Goal | Tasks |
|------|--------|
| **SDK core** | `TradeAgent` (or `AgentVaultClient`) with viem; chain presets (Base, Arbitrum). |
| **Treasury contract** | Fee treasury (no user deposit custody); **operator whitelist** (only whitelisted operator can execute); **performance fee 15%** on profit at withdraw/claim. Deploy on Base Sepolia or Base mainnet. |

**Exit:** Repo builds; treasury contract deployed with operator whitelist; SDK can connect to treasury.

---

### Day 2 — autoSwap (required) + 1 optional

| Goal | Tasks |
|------|--------|
| **autoSwap** | Best route (Uniswap V3 + multi-hop via QuoterV2/SwapRouter); slippage guard; **simulate default**. |
| **One optional** | **yieldOptimize** (Aave lend/borrow/loop or supply) **or** **rebalancePortfolio** (target weights); simulate default. |
| **Safety** | Simulate mode default; health factor read before/after borrow; max drawdown check. |

**Exit:** User funds in wallet/positions; agent can autoSwap + 1 optional action (dry-run and live); fee to treasury when profit is realized.

---

### Day 3 — Audit log + finish optional

| Goal | Tasks |
|------|--------|
| **getReport()** | PnL, trade history, current positions; append-only audit log. |
| **Finish** | If Day 2 not done: complete yieldOptimize or rebalancePortfolio. |

**Exit:** getReport() usable; users see PnL and history. (Arbitrage → post-MVP.)

---

### Day 4 — Agent tool schema

| Goal | Tasks |
|------|--------|
| **LangGraph / tool schema** | Export tools for LangGraph (or OpenAI / Vercel AI SDK): autoSwap + in-scope optional action (yieldOptimize or rebalance) with correct params and descriptions. |

**Exit:** LLM agent can call trading actions via standard tool-calling.

---

### Day 5 — Skill + demo + ship

| Goal | Tasks |
|------|--------|
| **SKILL.md** | When to use, install, risk params (maxDrawdown, minHealthFactor), few-shot prompts, integration one-liners. |
| **Demo agent** | Example: *"Optimize yield for 1000 USDC on Base, max 10% drawdown"* — simulate then live (testnet or mainnet). |
| **Docs + monetize** | README/landing updated; **testnet free**; **mainnet**: performance + volume fee on. Publish treasury contract on Base/Arbitrum. |

**Exit:** MVP complete; treasury contract live; docs and demo ready; revenue when users realize profit via the agent (fee to treasury).

---

## Monetize early (tactics)

- **Testnet:** Free to use; no fee or reduced fee so builders and judges can try.
- **Mainnet:** Turn on performance fee (e.g. 15%) and optional volume fee (e.g. 0.02%) when withdrawing or claiming.
- **Chains:** Base and Arbitrum first (low gas, high L2 activity).
- **Post-MVP:** SaaS dashboard ($29–299/mo) for monitoring agent performance, setting risk params, viewing reports.

---

## Post-MVP (backlog)

- **arbitrageDetectAndExecute** — DEX price diff + Aave flashloan.
- Management fee (0.5–2% AUM/year) in treasury; volume fee per trade.
- More chains (Ethereum L1, other L2s).
- Session key / ERC-4337 (scoped wallet) for “agent can only trade X% of portfolio”.
- Yearn-style strategies beyond Aave loop.
- Fiat ramp / compliance (KYC) if needed for broader users.
