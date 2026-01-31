---
name: lifi
description: Cross-chain swap and bridge toolkit using LI.FI SDK. Build multi-chain token transfers, DEX aggregation, and bridging between EVM, Solana, Bitcoin, and SUI chains.
---

# LI.FI SDK

Cross-chain and on-chain swap and bridging toolkit for TypeScript/JavaScript applications.

## When to Use

Use this skill when:
- Building cross-chain swap or bridge functionality
- Integrating multi-chain token transfers
- Implementing DEX aggregation across chains
- Working with li.fi, lifi, or cross-chain bridging
- Building apps that need to move tokens between EVM, Solana, Bitcoin (UTXO), or SUI chains

## Installation

```bash
npm install @lifi/sdk
# or
pnpm add @lifi/sdk
# or
yarn add @lifi/sdk
```

## Configuration

### Basic Setup

```typescript
import { createConfig } from '@lifi/sdk'

createConfig({
  integrator: 'YourAppName', // Required: max 23 chars (letters, numbers, hyphens, underscores, dots)
})
```

### Full Configuration Options

```typescript
import { createConfig, ChainId } from '@lifi/sdk'

createConfig({
  integrator: 'YourAppName',           // Required
  apiKey: 'your-api-key',              // Optional: for higher rate limits
  apiUrl: 'https://li.quest/v1',       // Optional: custom endpoint
  userId: 'user-tracking-id',          // Optional
  preloadChains: true,                 // Optional: auto-load chains at startup
  disableVersionCheck: false,          // Optional
  rpcUrls: {                           // Optional: custom RPC URLs
    [ChainId.ARB]: ['https://arbitrum.rpc.com/'],
    [ChainId.SOL]: ['https://solana.rpc.com/'],
  },
  routeOptions: {                      // Optional: default route options
    order: 'CHEAPEST',
    slippage: 0.005,
  },
})
```

### Dynamic Configuration Updates

```typescript
import { config } from '@lifi/sdk'

// Get current config
const currentConfig = config.get()

// Update config
config.set({ apiKey: 'new-key' })

// Manage chains
const chains = await config.getChains()
config.setChains(customChains)

// Manage RPC URLs
const rpcs = config.getRPCUrls()
config.setRPCUrls({ [ChainId.ETH]: ['https://eth.rpc.com/'] })
```

## Provider Setup

Providers are required for executing routes/quotes. The SDK supports EVM, Solana, UTXO (Bitcoin), and SUI.

### EVM Provider (Viem/Wagmi)

#### With Local Account (Backend/Testing)

```typescript
import { createConfig, EVM } from '@lifi/sdk'
import { createWalletClient, http } from 'viem'
import { privateKeyToAccount } from 'viem/accounts'
import { mainnet, arbitrum, optimism } from 'viem/chains'

const account = privateKeyToAccount('0x...')
const chains = [mainnet, arbitrum, optimism]

createConfig({
  integrator: 'YourAppName',
  providers: [
    EVM({
      getWalletClient: async () => createWalletClient({
        account,
        chain: mainnet,
        transport: http(),
      }),
      switchChain: async (chainId) => createWalletClient({
        account,
        chain: chains.find(c => c.id === chainId),
        transport: http(),
      }),
    }),
  ],
})
```

#### With Wagmi (Frontend)

```typescript
import { createConfig, EVM } from '@lifi/sdk'
import { useWalletClient, useSwitchChain } from 'wagmi'
import { getWalletClient } from '@wagmi/core'

// In a React component
function WalletProvider({ children }) {
  const { data: walletClient } = useWalletClient()
  const { switchChainAsync } = useSwitchChain()

  useEffect(() => {
    createConfig({
      integrator: 'YourAppName',
      providers: [
        EVM({
          getWalletClient: async () => walletClient,
          switchChain: async (chainId) => {
            await switchChainAsync({ chainId })
            return getWalletClient({ chainId })
          },
        }),
      ],
    })
  }, [walletClient])

  return children
}
```

### Solana Provider

#### With Local Keypair (Backend/Testing)

```typescript
import { createConfig, Solana, KeypairWalletAdapter } from '@lifi/sdk'
import { Keypair } from '@solana/web3.js'

const keypair = Keypair.fromSecretKey(Uint8Array.from([...]))
const adapter = new KeypairWalletAdapter(keypair)

createConfig({
  integrator: 'YourAppName',
  providers: [
    Solana({
      getWalletAdapter: async () => adapter,
    }),
  ],
})
```

#### With Wallet Adapter (Frontend)

```typescript
import { createConfig, Solana } from '@lifi/sdk'
import { useWallet } from '@solana/wallet-adapter-react'

function WalletProvider({ children }) {
  const wallet = useWallet()

  useEffect(() => {
    if (wallet.connected) {
      createConfig({
        integrator: 'YourAppName',
        providers: [
          Solana({
            getWalletAdapter: async () => wallet,
          }),
        ],
      })
    }
  }, [wallet])

  return children
}
```

### SUI Provider

```typescript
import { createConfig, SUI } from '@lifi/sdk'
import { useCurrentWallet } from '@mysten/dapp-kit'

function WalletProvider({ children }) {
  const { currentWallet } = useCurrentWallet()

  useEffect(() => {
    if (currentWallet) {
      createConfig({
        integrator: 'YourAppName',
        providers: [
          SUI({
            getWallet: async () => currentWallet,
          }),
        ],
      })
    }
  }, [currentWallet])

  return children
}
```

### UTXO (Bitcoin) Provider

```typescript
import { createConfig, UTXO } from '@lifi/sdk'
import { getConnectorClient } from '@bigmi/core'

createConfig({
  integrator: 'YourAppName',
  providers: [
    UTXO({
      getWalletClient: async () => getConnectorClient(bigmiConfig),
    }),
  ],
})
```

## Getting Quotes and Routes

### Get a Single Quote

Returns the best option with transaction data included.

```typescript
import { getQuote, ChainId } from '@lifi/sdk'

const quote = await getQuote({
  fromChain: ChainId.ARB,           // Source chain
  toChain: ChainId.OPT,             // Destination chain
  fromToken: '0xaf88d065e77c8cC2239327C5EDb3A432268e5831', // USDC on Arbitrum
  toToken: '0xDA10009cBd5D07dd0CeCc66161FC93D7c9000da1',   // DAI on Optimism
  fromAmount: '10000000',           // 10 USDC (6 decimals)
  fromAddress: '0x...',             // Sender wallet
  toAddress: '0x...',               // Optional: different recipient
})
```

### Get Multiple Routes

Returns multiple options without transaction data (must execute separately).

```typescript
import { getRoutes, ChainId } from '@lifi/sdk'

const result = await getRoutes({
  fromChainId: ChainId.ARB,
  toChainId: ChainId.OPT,
  fromTokenAddress: '0xaf88d065e77c8cC2239327C5EDb3A432268e5831',
  toTokenAddress: '0xDA10009cBd5D07dd0CeCc66161FC93D7c9000da1',
  fromAmount: '10000000',
  fromAddress: '0x...',
  options: {
    order: 'CHEAPEST',              // or 'FASTEST'
    slippage: 0.005,                // 0.5%
    maxPriceImpact: 0.01,           // 1% max price impact
  },
})

const routes = result.routes
```

### Route Options

```typescript
const options = {
  // Routing preferences
  order: 'CHEAPEST',                // 'CHEAPEST' | 'FASTEST'
  slippage: 0.005,                  // Decimal (0.005 = 0.5%)
  maxPriceImpact: 0.01,             // Filter routes above this

  // Integration
  integrator: 'YourAppName',
  fee: 0.003,                       // Integrator fee (requires verification)
  referrer: '0x...',                // Referrer address

  // Bridge/Exchange filtering
  bridges: {
    allow: ['stargate', 'hop'],     // Whitelist
    deny: ['multichain'],           // Blacklist
    prefer: ['stargate'],           // Prioritize
  },
  exchanges: {
    allow: ['uniswap', '1inch'],
    deny: ['sushiswap'],
  },

  // Advanced
  allowSwitchChain: true,           // Enable 2-step routes
  allowDestinationCall: true,       // Enable destination contract calls
}
```

## Executing Routes

### Basic Execution

```typescript
import { executeRoute, getRoutes } from '@lifi/sdk'

const result = await getRoutes({
  fromChainId: 42161,
  toChainId: 10,
  fromTokenAddress: '0xaf88d065e77c8cC2239327C5EDb3A432268e5831',
  toTokenAddress: '0xDA10009cBd5D07dd0CeCc66161FC93D7c9000da1',
  fromAmount: '10000000',
  fromAddress: '0x...',
})

const route = result.routes[0]
const executedRoute = await executeRoute(route)
```

### Execute with Hooks

```typescript
const executedRoute = await executeRoute(route, {
  // Called when route state changes
  updateRouteHook(updatedRoute) {
    console.log('Route updated:', updatedRoute)

    // Track transaction hashes
    updatedRoute.steps.forEach((step, index) => {
      step.execution?.process.forEach((process) => {
        if (process.txHash) {
          console.log(`Step ${index} tx:`, process.txHash)
        }
      })
    })
  },

  // Modify transaction before sending (gas, etc.)
  updateTransactionRequestHook(txRequest) {
    return {
      ...txRequest,
      gasLimit: txRequest.gasLimit * 1.2n, // 20% buffer
    }
  },

  // Handle exchange rate changes during execution
  acceptExchangeRateUpdateHook(params) {
    const { oldRate, newRate } = params
    const change = Math.abs((newRate - oldRate) / oldRate)
    return change < 0.02 // Accept up to 2% change
  },

  // Handle chain switching
  switchChainHook(chainId) {
    console.log('Switching to chain:', chainId)
    // Return new wallet client for the chain
  },
})
```

### Execute a Quote

```typescript
import { convertQuoteToRoute, executeRoute, getQuote } from '@lifi/sdk'

const quote = await getQuote({
  fromChain: 42161,
  toChain: 10,
  fromToken: '0xaf88d065e77c8cC2239327C5EDb3A432268e5831',
  toToken: '0xDA10009cBd5D07dd0CeCc66161FC93D7c9000da1',
  fromAmount: '10000000',
  fromAddress: '0x...',
})

const route = convertQuoteToRoute(quote)
const executedRoute = await executeRoute(route)
```

### Background Execution

```typescript
const executedRoute = await executeRoute(route, {
  executeInBackground: true, // Pauses when user interaction needed
})
```

### Resume Failed/Halted Routes

```typescript
import { resumeRoute } from '@lifi/sdk'

// Resume from where it stopped
const executedRoute = await resumeRoute(savedRoute, {
  updateRouteHook(route) {
    console.log('Resumed route progress:', route)
  },
})
```

### Stop Execution

```typescript
import { stopRouteExecution } from '@lifi/sdk'

// Halts pending interactions (signed txs continue on-chain)
stopRouteExecution(route)
```

## Contract Calls (Zaps)

Execute arbitrary contract calls on destination chain after bridging.

```typescript
import { getContractCallsQuote } from '@lifi/sdk'

const quote = await getContractCallsQuote({
  fromAddress: '0x...',
  fromChain: 10,                    // Optimism
  fromToken: '0x0000000000000000000000000000000000000000', // ETH
  toAmount: '8500000000000',        // Amount needed for contract call
  toChain: 8453,                    // Base
  toToken: '0x0000000000000000000000000000000000000000',
  contractCalls: [
    {
      fromAmount: '8500000000000',
      fromTokenAddress: '0x0000000000000000000000000000000000000000',
      toContractAddress: '0x0000000000000068F116a894984e2DB1123eB395',
      toContractCallData: '0xe7acab24...', // Encoded contract call
      toContractGasLimit: '200000',
    },
  ],
})
```

**Important Notes:**
- Contract calls are executed by the executor contract, not the user's wallet
- `msg.sender` in the destination contract will be the executor, not the user
- Set `contractOutputsToken` if tokens should be forwarded to the user after execution

## Token Management

### Get Tokens

```typescript
import { getTokens, getToken } from '@lifi/sdk'

// Get all tokens on specific chains
const tokens = await getTokens({
  chainIds: [1, 42161, 10],
})

// Get specific token
const token = await getToken({
  chain: 42161,
  token: '0xaf88d065e77c8cC2239327C5EDb3A432268e5831', // or symbol: 'USDC'
})
```

### Get Token Balances

```typescript
import { getTokenBalance, getTokenBalances, getTokenBalancesByChain } from '@lifi/sdk'

// Single token balance
const balance = await getTokenBalance(
  '0xWalletAddress',
  { chainId: 42161, address: '0xTokenAddress' }
)

// Multiple tokens
const balances = await getTokenBalances(
  '0xWalletAddress',
  [
    { chainId: 42161, address: '0xToken1' },
    { chainId: 10, address: '0xToken2' },
  ]
)

// All tokens on specific chains
const chainBalances = await getTokenBalancesByChain(
  '0xWalletAddress',
  [42161, 10, 8453]
)
```

### Token Allowances (EVM Only)

```typescript
import {
  getTokenAllowance,
  getTokenAllowanceMulticall,
  setTokenAllowance,
  revokeTokenApproval,
} from '@lifi/sdk'

// Check allowance
const allowance = await getTokenAllowance(
  '0xTokenAddress',
  '0xWalletAddress',
  '0xSpenderAddress'
)

// Check multiple allowances
const allowances = await getTokenAllowanceMulticall(
  '0xWalletAddress',
  [
    { token: '0xToken1', spender: '0xSpender1' },
    { token: '0xToken2', spender: '0xSpender2' },
  ]
)

// Set approval (infinite)
const txHash = await setTokenAllowance({
  tokenAddress: '0xTokenAddress',
  spenderAddress: '0xSpenderAddress',
  amount: '0xffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff',
})

// Revoke approval
await revokeTokenApproval({
  tokenAddress: '0xTokenAddress',
  spenderAddress: '0xSpenderAddress',
})
```

## Chains and Tools

### Get Available Chains

```typescript
import { getChains } from '@lifi/sdk'

// All chains
const chains = await getChains()

// Filter by type
const evmChains = await getChains({ chainTypes: ['EVM'] })
```

### Get Available Tools (Bridges/DEXs)

```typescript
import { getTools } from '@lifi/sdk'

const tools = await getTools()
// tools.bridges - available bridges
// tools.exchanges - available DEXs

// Filter by chains
const toolsForChains = await getTools({ chains: [42161, 10] })
```

### Get Available Connections

```typescript
import { getConnections } from '@lifi/sdk'

// Find token pairs that can be exchanged
const connections = await getConnections({
  fromChain: 42161,
  toChain: 10,
  fromToken: '0xUSDC...',
  allowBridges: ['stargate'],
})
```

## Common Chain IDs

```typescript
import { ChainId } from '@lifi/sdk'

ChainId.ETH  // 1 - Ethereum
ChainId.ARB  // 42161 - Arbitrum
ChainId.OPT  // 10 - Optimism
ChainId.BSC  // 56 - BNB Chain
ChainId.POL  // 137 - Polygon
ChainId.AVA  // 43114 - Avalanche
ChainId.BAS  // 8453 - Base
ChainId.SOL  // 1151111081099710 - Solana
```

## Native Token Address

Use the zero address for native tokens (ETH, SOL, etc.):

```typescript
const NATIVE_TOKEN = '0x0000000000000000000000000000000000000000'
```

## Error Handling

```typescript
import { executeRoute } from '@lifi/sdk'

try {
  const result = await executeRoute(route, {
    updateRouteHook(route) {
      // Check for failed steps
      route.steps.forEach((step) => {
        if (step.execution?.status === 'FAILED') {
          console.error('Step failed:', step.execution.process)
        }
      })
    },
  })
} catch (error) {
  if (error.code === 'INSUFFICIENT_FUNDS') {
    console.error('Not enough balance')
  } else if (error.code === 'USER_REJECTED') {
    console.error('User rejected transaction')
  } else {
    console.error('Execution failed:', error)
  }
}
```

## Rate Limits

- Default: 10 requests/second
- With API key: Higher limits available
- Use private RPC URLs to avoid rate limiting on balance checks

## Best Practices

1. **Always configure an integrator name** - Required for tracking and analytics
2. **Use custom RPC URLs** - Avoid rate limits and improve reliability
3. **Handle exchange rate updates** - Implement `acceptExchangeRateUpdateHook` for production
4. **Save route state** - Use `resumeRoute` to handle page refreshes or failures
5. **Set appropriate slippage** - 0.5% (0.005) is common, adjust for volatile pairs
6. **Filter bridges/exchanges** - Use allow/deny lists for better control

## Documentation

- [Official Docs](https://docs.li.fi)
- [SDK Overview](https://docs.li.fi/sdk/overview)
- [GitHub Repository](https://github.com/lifinance/sdk)
- [NPM Package](https://www.npmjs.com/package/@lifi/sdk)
