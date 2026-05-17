# cross-chain-arbitrage

> Developer-facing notes. End-user content lives in [`SUMMARY.md`](./SUMMARY.md);
> agent instructions live in [`SKILL.md`](./SKILL.md).

## What this plugin does

Detects net-positive same-token arbitrage opportunities across EVM and
Solana chains using **only** the `onchainos` CLI. Always subtracts the live
bridge fee and chain-specific sell-leg gas from the gross spread, so the
agent never recommends a route that loses money once costs are paid.

## Repo layout

```
cross-chain-arbitrage/
├── .claude-plugin/
│   └── plugin.json     # Claude skill registration
├── plugin.yaml         # Plugin Store manifest
├── SKILL.md            # Agent instructions (commands, error handling, routing)
├── SUMMARY.md          # English user-facing summary (Overview / Prerequisites / Quick Start)
├── LICENSE             # MIT
└── README.md           # This file
```

## Trigger examples

The skill activates on prompts such as:

1. `Find me a cross-chain arbitrage on ETH between Ethereum, Arbitrum, and Base`
2. `Where is USDC cheapest right now across the top chains?`
3. `Scan for arb on WBTC, notional $5000`
4. `跨链搬砖：ETH 在哪条链最便宜`
5. `比较 USDC 在 ethereum / arbitrum / base / bnb / polygon 各链的价格，看看有没有套利机会`

It deliberately does **not** trigger on plain price queries, single-chain
swaps, MEV/sandwich requests, or CEX-vs-DEX arbitrage — those route to
their own dedicated skills (see SKILL.md "Skill Routing").

## Design choices

| Choice | Reason |
|---|---|
| Batched `market prices` | One round-trip, one timestamp; comparing prices fetched at different moments is meaningless for arbitrage. |
| Parallel `token search` + `cross-chain quote` | Wall-clock latency is dominated by sequential API calls; parallelising cuts ~1.8s on a 6-chain scan. |
| Top-3 quote cap | Bridge quoting is the most expensive call; quoting every pair wastes quota with no analytic benefit. |
| 30-second snapshot cache | Users often re-ask "what about Polygon?" within seconds — refetching is wasteful and would also produce an inconsistent snapshot. |
| 8-second per-quote soft timeout | One slow bridge cannot stall the whole report. |
| Sell-leg gas as static estimate | Lightweight guard against gas-eaten trades; live gas simulation per route would 5x the call count without changing the rank. |
| Explicit "no opportunity" message | The skill must NEVER recommend a route with `net_pnl_usd ≤ 0`; silence on no-opp would be misread as "missing data". |

## Local testing

```bash
# From the plugin-store repo root:
plugin-store lint skills/cross-chain-arbitrage

# Or trial-install:
plugin-store install cross-chain-arbitrage --local
```

Then trigger from your agent with any of the prompts above and verify:

- Default scan returns a price table for the 5 default EVM chains (+ Solana
  if the token has a Solana CA)
- Routes with `net_pnl_usd ≤ 0` do not appear in "Other positive-net routes"
- When the user says `refresh`, the cache is busted and a new snapshot is
  fetched
- Saying "execute leg 1" prompts for explicit row-specific confirmation
  before any broadcast

## License

MIT — see [LICENSE](./LICENSE).
