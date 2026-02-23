# @agentvault/defi

**Type-safe, unified TypeScript SDK for DeFi actions — Defi platforms**

`@agentvault/defi` provides a clean, consistent interface for core DeFi operations on two of the most widely used protocols:

- **Swap** tokens via Uniswap V3
- **Supply / lend** and **borrow** via Aave V3

The MVP is intentionally focused on these two protocols to ensure high reliability, fast iteration, and easy auditing.

**Scope (MVP)**  
- Uniswap V3 (swap) and Aave V3 (lend, borrow)  
- **Agent skill file** — a `SKILL.md` (or equivalent) bundled with the package so AI agents can install and use the SDK quickly via Cursor/IDE skills.

### Features

- **Agent skill file** — bundled `SKILL.md` for fast agent onboarding (install steps, when to use, examples)
- Single, predictable API across protocols
- Automatic token approval handling
- Built-in slippage protection, deadline enforcement, and simulation mode
- Normalized, typed errors (e.g. `SlippageExceededError`, `InsufficientCollateralError`)
- Full TypeScript support with strict interfaces
- Chain-agnostic — works with any EVM chain via viem (recommended) or ethers
- Designed for autonomous agents, bots, scripts, and automated workflows

### Installation

```bash
npm install @agentvault/defi viem
```

(viem is strongly recommended for its excellent type safety and small bundle size.)

### Agent skill file

The package includes a **skill file** (`SKILL.md`) so AI agents (e.g. Cursor, other agent runtimes) can discover, install, and use `@agentvault/defi` with minimal setup:

- **When to use** — swap tokens, supply to Aave, or borrow; DeFi automation and agent workflows
- **Install** — `npm install @agentvault/defi viem` and how to wire a wallet client
- **Quick usage** — copy-paste examples for `swap`, `lend`, and `borrow` with safe defaults (`simulate: true`, slippage, deadlines)

Agents that support skills can load this file to get consistent, up-to-date instructions and code snippets without reading the full README.

### Quick Start

```typescript
import { DeFiActions } from '@agentvault/defi';
import { createWalletClient, http } from 'viem';
import { baseSepolia } from 'viem/chains';

// Setup wallet client (use your secure signer / account)
const walletClient = createWalletClient({
  chain: baseSepolia,
  transport: http('https://sepolia.base.org'),
  account: yourAccount, // viem Account or secure signer
});

// Initialize the DeFi client
const defi = new DeFiActions(walletClient);

// 1. Swap on Uniswap V3
const swapTx = await defi.swap({
  fromToken: '0xfde4C96c8593536E31F229EA8f37b6ADa2699bb2', // USDT on Base Sepolia
  toToken:   '0x036CbD53842c5426634e7929541eC2318f3dCF7e', // USDC
  amount: 1000_000000n, // 1000 USDT (6 decimals)
  maxSlippagePercent: 0.7,
  deadlineMinutes: 20,
  simulate: false,
});

console.log('Swap tx hash:', swapTx);

// 2. Supply / lend to Aave V3
const supplyTx = await defi.lend({
  asset: '0x036CbD53842c5426634e7929541eC2318f3dCF7e', // USDC
  amount: 2500_000000n,
  useAsCollateral: true,
});

console.log('Supplied to Aave V3:', supplyTx);

// 3. Borrow from Aave V3 (after supplying collateral)
const borrowTx = await defi.borrow({
  asset: '0x036CbD53842c5426634e7929541eC2318f3dCF7e', // USDC
  amount: 800_000000n,
  interestRateMode: 'variable',
});

console.log('Borrowed:', borrowTx);
```

### Supported Protocols & Actions (v0.1 – MVP)

| Protocol     | Actions Supported              | Key Contracts Used                          | Typical Chains              |
| ------------ | ------------------------------ | ------------------------------------------- | --------------------------- |
| Uniswap V3   | swap                           | SwapRouter02 / QuoterV2 / Universal Router  | Base, Ethereum, Arbitrum    |
| Aave V3      | lend / supply, borrow           | Pool contract                                | Base, Ethereum, Polygon     |

### Method Signatures

#### `swap(params: SwapParams)`

```typescript
interface SwapParams {
  fromToken: `0x${string}`;
  toToken: `0x${string}`;
  amount: bigint;
  maxSlippagePercent?: number;   // default: 0.5
  deadlineMinutes?: number;      // default: 20
  simulate?: boolean;           // default: false
}
```

#### `lend(params: LendParams)`

```typescript
interface LendParams {
  asset: `0x${string}`;
  amount: bigint;
  useAsCollateral?: boolean;    // default: true
  simulate?: boolean;
}
```

#### `borrow(params: BorrowParams)`

```typescript
interface BorrowParams {
  asset: `0x${string}`;
  amount: bigint;
  interestRateMode?: 'variable' | 'stable';   // default: 'variable'
  simulate?: boolean;
}
```

### Configuration (optional)

```typescript
new DeFiActions(walletClient, {
  defaultSlippagePercent: 0.8,
  defaultDeadlineMinutes: 30,
  simulation: true,               // dry-run all calls during development
});
```

### Security & Best Practices

- Use a secure signer (never hardcode private keys)
- Always test with `simulate: true` first
- Check health factor / collateral before borrowing
- Wrap calls in try-catch + retry logic for production agents

### License

MIT

### Roadmap

- **Agent skill file** — ship `SKILL.md` (or equivalent) in the package for agent-friendly install and usage
- Withdraw & repay actions
- Multi-hop / best-route aggregation
- More Aave deployments & chains
- Gas estimation helpers
- Uniswap V4 support (when widely available)

Contributions welcome — especially bug fixes, new chains, or improved docs!

**Build reliable, safe DeFi automation.**
