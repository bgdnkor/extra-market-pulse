# Extra Market Pulse

> Live x402 MCP Server: Perps Funding/Arb, Deribit Options IV, Domain Agent-Readiness & OSV CVE OSINT

[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-io.github.bgdnkor/extra--market--pulse-blue)](https://registry.modelcontextprotocol.io/v0/servers?search=extra-market-pulse)
[![x402 Protocol](https://img.shields.io/badge/x402-v2%20USDC%20(Base%20%2F%20Solana)-green)](https://extra-market-pulse.extra-toolforge-4fba.workers.dev/.well-known/x402)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

No account, no API key, no signup. Connect any MCP client directly to the hosted Streamable HTTP endpoint or call the REST API with [x402](https://www.x402.org) USDC micropayments on Base or Solana.

## Hosted Endpoint

- **MCP (Streamable HTTP):** `https://extra-market-pulse.extra-toolforge-4fba.workers.dev/mcp`
- **x402 Discovery:** `https://extra-market-pulse.extra-toolforge-4fba.workers.dev/.well-known/x402`
- **Agent Docs (`llms.txt`):** `https://extra-market-pulse.extra-toolforge-4fba.workers.dev/llms.txt`
- **Official MCP Registry ID:** `io.github.bgdnkor/extra-market-pulse`

## Quick Connect (Claude Desktop / Cursor / MCP Clients)

```json
{
  "mcpServers": {
    "extra-market-pulse": {
      "type": "http",
      "url": "https://extra-market-pulse.extra-toolforge-4fba.workers.dev/mcp"
    }
  }
}
```

## Tools & Pricing

| Tool | Price | Description |
|---|---|---|
| `market_pulse_catalog` | Free | List all 12 live derivatives, domain & OSINT tools |
| `market_brief` / `perps_funding` / `deribit_iv` | `$0.03–$0.05` USDC | Live Hyperliquid/OKX perps funding arb, Deribit IV & Fear/Greed |
| `domain_agent_readiness` / `osv_cve` / `pkg_osint` | `$0.03–$0.05` USDC | Live DoH/RDAP/agent-readiness, OSV vulnerability & npm/PyPI/GitHub OSINT |

`initialize`, `tools/list`, and `market_pulse_catalog` are free. Paid endpoints cost `$0.03–$0.05` USDC on Base or Solana via x402 v2 (`PAYMENT-SIGNATURE` or MCP `_meta["x402/payment"]`).

## Verify Live (`curl`)

```bash
curl -s https://extra-market-pulse.extra-toolforge-4fba.workers.dev/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

## License

MIT
