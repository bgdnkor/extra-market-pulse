---
name: extra-market-pulse
description: Live x402 MCP Server: Perps Funding/Arb, Deribit Options IV, Domain Agent-Readiness & OSV CVE OSINT
homepage: https://extra-market-pulse.extra-toolforge-4fba.workers.dev
mcp_url: https://extra-market-pulse.extra-toolforge-4fba.workers.dev/mcp
registry_id: io.github.bgdnkor/extra-market-pulse
---

# Extra Market Pulse Skill

Connect via MCP Streamable HTTP at `https://extra-market-pulse.extra-toolforge-4fba.workers.dev/mcp` or discover REST x402 routes at `https://extra-market-pulse.extra-toolforge-4fba.workers.dev/.well-known/x402`.

| Tool | Price | Description |
|---|---|---|
| `market_pulse_catalog` | Free | List all 12 live derivatives, domain & OSINT tools |
| `market_brief` / `perps_funding` / `deribit_iv` | `$0.03–$0.05` USDC | Live Hyperliquid/OKX perps funding arb, Deribit IV & Fear/Greed |
| `domain_agent_readiness` / `osv_cve` / `pkg_osint` | `$0.03–$0.05` USDC | Live DoH/RDAP/agent-readiness, OSV vulnerability & npm/PyPI/GitHub OSINT |

`initialize`, `tools/list`, and `market_pulse_catalog` are free. Paid endpoints cost `$0.03–$0.05` USDC on Base or Solana via x402 v2 (`PAYMENT-SIGNATURE` or MCP `_meta["x402/payment"]`).
