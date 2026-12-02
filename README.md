# Long Tail Screener

A read-only Solana long-tail token and pool screener built for the CoinGecko API x Superteam Long Tail hackathon (Trading track).

Live demo: https://muse.ai/s/long-tail-screener-x0a6sxkvzxm6xjxb/tKivAQPMtD_KXF4-Rbu2vYk5Qj6gsa8SZh1PM1W3OQw

## Problem

Thousands of new Solana pools appear constantly, and most visible volume is churn on thin liquidity. Long Tail Screener surfaces pools with real depth and consistent momentum, and flags churn traps, thin liquidity, one-sided flow, spikes, young pools, and FDV stretch with the actual numbers behind each flag.

## What it does

- Screens Solana trending and new pools in one view.
- Computes a transparent Tail Score (0-100) from returned fields only: liquidity depth, turnover health, momentum consistency across 1h/6h/24h, trader breadth, and pool age.
- Adds six risk flags with thresholds and printed evidence: thin liquidity, churn trap, one-sided flow, spike risk, young pool, and FDV stretch.
- Provides a Cleanest setups view (no flags, Tail Score at least 60), a Flagged view, a liquidity-vs-volume map, a compare tray for up to three pools, a watchlist, and a full methodology panel.
- States plainly what it cannot see: holder concentration, contract permissions, and wash trading beyond returned aggregates.

No trade execution, no price predictions, and no invented stats.

## Setup

Open `index.html` in a browser, or serve the folder with any static file server:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

The demo attempts a fresh GeckoTerminal fetch on load and falls back to a dated embedded snapshot when the fetch is unavailable. The freshness state is shown in the interface.

## How CoinGecko API is used

CoinGecko data drives the product through GeckoTerminal pool data:

- Trending Solana pools endpoint: supplies the trending pool set with price, 1h/6h/24h change, liquidity, volume, FDV, transactions, traders, and pool age.
- New Solana pools endpoint: supplies newly created pools so young-pool and thin-liquidity risk can be screened early.

Those returned fields power the Tail Score, verdicts, risk flags, map, compare tray, and ledger. CoinGecko/GeckoTerminal data is attributed wherever it is shown.

Copy `.env.example` to `.env` if you wire in a CoinGecko API key for expanded endpoints. Never commit real keys.

## How Solana is used

The screener is built specifically for Solana long-tail markets: it screens Solana pools and tokens, ranks them by depth and momentum quality, and links each pool out to its GeckoTerminal pool page for on-chain follow-up. It is read-only by design, so it helps traders decide where to look next without executing trades.

## Risk methodology

- Thin liquidity: liquidity under $25K.
- Churn trap: 24h volume / liquidity above 5x.
- One-sided flow: buys at or below 25% or at or above 75% of at least 100 transactions.
- Spike risk: absolute 1h move at least 20% diverging from the 6h/24h windows.
- Young pool: age under 24h.
- FDV stretch: FDV above 50x liquidity.

Every flag prints the returned numbers behind it, and clean pools state that no flags fired from the returned fields.

## Built during the hackathon

Built during the Long Tail hackathon window, 1-15 Dec 2026, for the Trading track.
