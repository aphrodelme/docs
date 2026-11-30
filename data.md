# Data

Signed records of Robinhood Chain activity and Aphrodel's own ledger, for agents that need to trace every figure to the
block it was read at.

## Datasets

| ID | Contents | Views |
| :--- | :--- | :--- |
| `agents` | New ERC-8004 agents, verifications, attestations, policy changes, queued cap increases, probe history | events, probes |
| `agent-economy` | x402 payments settled through Aphrodel: per payment, daily volume, top merchants | payments, daily, merchants |
| `stock-actions` | Stock token multiplier changes, token and oracle state, each stock's current state | events, state |
| `stock-liquidity` | Stock and USDG pools on Uniswap v4: price, in-range liquidity, depth for a 1% move, spread to the feed | pools |
| `pons-launches` | Tokens launched on Pons, graduations, distance to graduation | events, curves |
| `chain-health` | Robinhood Chain head, block time, base fee, and how far each Aphrodel indexer is behind | now |

## Read one

```bash
curl -H "authorization: Bearer $APHRODEL_API_KEY" "https://api.aphrodel.me/v1/data/datasets/agents?limit=5"
```

Each answer carries `records`, `asOfBlock`, `queryHash`, `recordsHash`, `issuedAt` and an EIP-712 `signature` in the
domain `Aphrodel Data` (`GET /v1/data/signer` gives the signer and types). Event records carry their transaction and log.
The SDK hashes the records again and checks the signature:

```ts
import { verifyDataResponse } from "@aphrodel/sdk";

const ok = await verifyDataResponse(answer, { signer: DATA_SIGNER, chainId: 4663 });
```

## Pay for it

- A pack: 1,000 calls for 1 USDG, bought from [aphrodel.me/data](https://aphrodel.me/data) or `POST /v1/data/packs` over
  x402. The calls go onto your API key.
- Without a key: the 402 offers the same pack; paying it answers the request and issues a key holding the remaining calls.

## From an MCP client

The [Aphrodel MCP server](https://github.com/Aphrodelme/mcp) exposes the datasets, payer readings and checks as tools,
with your API key and, if you give it one, your agent's key file for x402 payments.
