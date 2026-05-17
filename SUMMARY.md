## Overview

Cross-Chain Arbitrage Scanner detects same-token price gaps across EVM and Solana chains, deducts the live bridge fee and sell-leg gas, and surfaces only routes with positive net profit. Built entirely on the onchainos CLI — no external APIs.

Core operations:

- Resolve token contract addresses per chain in parallel (`onchainos token search`)
- Fetch a coherent multi-chain price snapshot in a single call (`onchainos market prices`)
- Quote the top 3 best gross-spread routes in parallel (`onchainos cross-chain quote`)
- Compute net P&L by subtracting live bridge fee and chain-specific sell-leg gas
- Optionally execute the buy → bridge → sell legs end-to-end with row-specific user confirmation

Tags: `arbitrage` `cross-chain` `bridge` `dex` `onchainos` `multi-chain` `analytics`

## Prerequisites

- No IP/region restrictions (individual onchainos endpoints may be geo-blocked; see Error Handling)
- Supported chains by default: Ethereum, Arbitrum, Base, BNB Chain, Polygon, Solana (user can override)
- Supported tokens: any token resolvable via `onchainos token search` on each scanned chain
- onchainos CLI installed and on `PATH` (`npx skills add okx/onchainos-skills`)
- For execution mode only: a logged-in OKX Agentic Wallet with native gas balance on the buy chain
- No `pip install` required; the skill is pure Markdown orchestration

## Quick Start

1. **Install the plugin**: `npx skills add okx/plugin-store --skill cross-chain-arbitrage`
2. **Verify the CLI**: run `onchainos --version`. If the binary is missing, follow the install prompt; if you plan to execute trades, also run `onchainos wallet status` and log in.
3. **Run a signal scan**: ask your agent something like "find me cross-chain arbitrage on ETH" or "比较 USDC 在各链的价格，看看有没有套利机会". The default scans the top-5 EVM chains plus Solana at a $1,000 notional.
4. **Refine parameters**: override the chain set with `chains: ethereum, arbitrum, base` or the size with `size: $5000`. The skill caches the snapshot for 30 seconds, so follow-up questions stay coherent and cheap.
5. **Read the report**: every row shows gross spread, live bridge fee, sell-leg gas, and net P&L. Routes where net P&L ≤ 0 are filtered out; if every route is unprofitable, the skill says so explicitly and does not recommend a trade.
6. **Execute optionally**: when you say "execute leg 1", the skill re-verifies the quote is <30s fresh, then runs the buy leg (`onchainos swap execute`), bridge leg (`onchainos cross-chain execute`), and sell leg with explicit row-specific confirmation before each broadcast. Bridge ETAs are estimates — capital is exposed on the source chain until settlement.
