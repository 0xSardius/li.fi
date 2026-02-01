# LI.FI Agent Skill

Cross-chain swap and bridge toolkit skill for AI coding agents. Provides comprehensive guidance for building with the [LI.FI SDK](https://docs.li.fi).

## Installation

```bash
curl -sL skills.sh/i | sh -s -- 0xSardius/li.fi
```

Or using npx:

```bash
npx @anthropic-ai/claude-code skills add 0xSardius/li.fi
```

## What This Skill Provides

- **Configuration** - SDK setup with `createConfig()`, RPC URLs, API keys
- **Provider Setup** - EVM (Viem/Wagmi), Solana, SUI, and Bitcoin (UTXO) wallet integration
- **Quotes & Routes** - `getQuote()`, `getRoutes()` with filtering options
- **Execution** - `executeRoute()` with hooks for progress tracking, rate updates, chain switching
- **Contract Calls (Zaps)** - Destination chain contract execution after bridging
- **Token Management** - Balances, allowances, approvals
- **Chains & Tools** - Available bridges, DEXs, and connections

## Supported Chains

- EVM chains (Ethereum, Arbitrum, Optimism, Base, Polygon, etc.)
- Solana
- Bitcoin (UTXO)
- SUI

## Links

- [LI.FI Documentation](https://docs.li.fi)
- [LI.FI SDK GitHub](https://github.com/lifinance/sdk)
- [NPM Package](https://www.npmjs.com/package/@lifi/sdk)

## License

MIT
