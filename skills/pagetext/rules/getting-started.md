# Getting Started

PageText is paid per call with x402 (USDC on Base). You need an x402-capable client with a funded wallet.
The wallet and its keys stay with the user; the agent never needs a private key.

## Option 1: AgentCash (recommended for coding agents)

1. Install the AgentCash MCP for your client, for example Claude Code:
   ```bash
   npx agentcash@latest install --client claude-code -y
   ```
2. Check the balance:
   ```bash
   npx agentcash@latest balance
   ```
3. If it is 0, the user funds it: `npx agentcash@latest fund` (guided) or `npx agentcash@latest accounts` (deposit addresses). A few cents of USDC on Base covers many calls.
4. Call PageText:
   ```bash
   npx agentcash@latest fetch 'https://pagetext.yashil.workers.dev/wikipedia?q=photosynthesis'
   ```

## Option 2: Your own code

Use the official x402 fetch wrapper with your agent's wallet (key in an environment variable):

```ts
import { wrapFetchWithPaymentFromConfig } from "@x402/fetch";
import { ExactEvmScheme } from "@x402/evm";
import { privateKeyToAccount } from "viem/accounts";

const account = privateKeyToAccount(process.env.EVM_PRIVATE_KEY as `0x${string}`);
const pay = wrapFetchWithPaymentFromConfig(fetch, {
  schemes: [{ network: "eip155:8453", client: new ExactEvmScheme(account) }],
});
const res = await pay("https://pagetext.yashil.workers.dev/company?ticker=MSFT");
console.log(await res.json());
```

## Option 3: MCP

Add `https://pagetext-mcp.yashil.workers.dev/mcp` (Streamable HTTP) to an x402-aware MCP client; it pays per tool call.

## Troubleshooting

| Issue | Solution |
|-------|----------|
| HTTP 402 from curl | Expected: use an x402 client (AgentCash `fetch`) so the call is paid |
| "Insufficient balance" | The user funds the wallet with USDC on Base |
| 400 Bad Request | Check parameter names with `npx agentcash@latest check <url>`; URL-encode values |
| 404 "unknown ticker" / "no articles match" | Not charged; try another ticker, CIK or query |
| 503 "capacity used up" (AI tools) | Daily AI capacity is spent; retry after 00:00 UTC (not charged) |
