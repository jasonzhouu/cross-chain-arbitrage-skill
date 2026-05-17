# Changelog

## 1.2.0 — 2026-05-17

### Added
- **Tunable parameters block** (slippage, MEV, hop stable, price-impact
  cap, quote timeout) up-front so the agent and the user share one
  vocabulary. Documents the **CLI's slippage-unit mismatch**
  (`cross-chain quote` decimal vs `swap execute` percent) — the most
  common foot-gun in the previous version.
- **MEV-protection guidance** on every execution step. `--mev-protection`
  on Ethereum / BSC / Base for swap execute; on Solana paired with
  `--tips 0.0001` (Jito tip). Silently omit on chains where the flag is
  rejected — never error-cascade the user.
- **Step 4c — USDT-hop secondary fallback**, fires only for pairs that
  Step 4b couldn't route. Canonical USDT address table for 8 chains.
  Tag `(via USDT hop)` in the report so the user can distinguish stable
  paths.
- **Step 9 — Hop execution flow** (was unspecified in 1.1.0). Three
  sequential `swap execute` / `cross-chain execute` / `swap execute`
  calls with **per-leg confirmation gates** and explicit state-on-abort
  reporting ("you're now holding 999.14 USDC on Ethereum; sell-side swap
  not executed").
- **Portable quote-timeout guidance**: stops assuming `timeout` exists
  on the host shell. Documents `gtimeout` (macOS via coreutils), the
  `perl -e 'alarm(8); exec ...'` fallback, and agent-orchestrated
  cancellation as the canonical recipe.
- New error-handling rows for slippage-unit confusion, MEV unsupported
  chain, slippage-too-tight (`82202`), and USDC-leg failure cascading
  to USDT.

### Changed
- Step 4 `cross-chain quote` shape now includes `--slippage 0.01` and
  references the unified `quote_timeout_s` budget instead of an
  inline literal.
- Steps 6 and 8 (direct-path execution) now include slippage + MEV
  flags inline with sanity notes on which chains support what.
- Example 1 flow updated to describe the 4 → 4b → 4c cascade.
- Two new efficiency rules: USDT cascade is secondary, not parallel;
  MEV only enabled where it actually changes the relay path.

### Why
Real-world use of v1.1.0 surfaced three things:
1. Users on macOS without GNU coreutils saw the literal `timeout`
   reference and got `command not found` — fixed.
2. The execution flow for hop routes (Steps 6–8) referenced the direct
   bridge primitive that doesn't exist for hop — fixed by adding the
   dedicated Step 9.
3. Without explicit MEV/slippage flags, the agent was either omitting
   them (silent default with surprise outcomes) or pasting them
   incorrectly (decimal vs percent) — fixed with the Tunable parameters
   block and per-step inline reminders.

## 1.1.0 — 2026-05-17

### Added
- **Step 4b: Stablecoin-hop fallback.** When the direct cross-chain
  bridge has no route (empty `routerList` or OKX error 82000), the skill
  now automatically prices a three-leg path: sell the token for USDC on
  the source chain, bridge USDC, buy the token back on the destination
  chain. This unlocks meaningful coverage of long-tail tokens (LINK,
  AAVE, UNI, etc.) that have no direct bridge pools in the OKX
  aggregator.
- Canonical USDC contract address table for 8 chains (Ethereum, Polygon,
  BNB, Base, Arbitrum, Optimism, Avalanche, Solana). The hop never
  guesses or substitutes USDT.
- Hop price-impact gating (>1.5% on either DEX leg flags the route as
  high-impact and de-prioritises it).
- Hop routes are tagged `(via USDC hop)` in the report so users see that
  the route has more legs and more failure modes than direct.
- New error-handling rows for empty `dexRouterList` and high
  `priceImpactPercent`.

### Changed
- Overview now explains the direct-vs-hop split.
- Step 4 no longer drops a pair when `routerList` is empty — it falls
  through to Step 4b before giving up.
- Step 5 net-P&L formula handles both direct and hop paths; when both
  exist for the same pair, keeps the higher-PnL one and discards the
  other.

### Why
Direct token↔token bridges in OKX's aggregator exist almost exclusively
for stablecoins and native gas tokens. v1.0.0 returned "no opportunity"
for nearly every non-stablecoin scan, even on liquid mega-caps like
LINK. v1.1.0 actually prices the realistic execution path and surfaces
a concrete cost breakdown (or a real profitable opportunity when one
exists).

## 1.0.0

Initial release.
