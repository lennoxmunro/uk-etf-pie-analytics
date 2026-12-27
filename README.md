# UK ETF Pie Analytics (Preview)

**Portfolio analytics, look-through overlap, and buy-only cash rebalancing built specifically for UK ISA & SIPP investors.**

Most portfolio backtesters lean heavily toward US investors—relying on monthly USD returns, ignoring GBP currency drag, and hiding underlying stock concentration across London Stock Exchange (LSE) ETFs.

---

### Key Capabilities

#### 1. Daily GBP Backtesting & All-In UK Cost Drag
- Evaluates LSE-listed ETFs (`CSP1.L`, `IITU.L`, `VWRP.L`, `VGOV.L`, `SGLN.L`, etc.) in **GBP** with daily rebalancing drift bands, bid-ask spread assumptions, and ongoing fund charges (OCF) deducted.
- Tracks both simulated target pies and actual live holdings/deposits over custom date ranges.

![Performance Overview](screenshots/performance.png)

#### 2. "What Do I Really Own?" — Underlying Stock & Sector Overlap
- Aggregates underlying company exposure across every ETF in your pie so you can spot hidden concentration (e.g., holding >10% in a single mega-cap tech stock across three different funds).

![Look-Through Overlap](screenshots/overlap.png)

#### 3. Buy-Only Cash-Flow Rebalancing
- Allocates new monthly deposits strictly across underweight ETFs—calculating exact whole or fractional share orders with **zero sells**, avoiding unnecessary spreads and Capital Gains Tax (CGT) events in a GIA.

![Buy-Only Allocation](screenshots/allocation.png)

#### 4. Plain-English Risk & Historical Stress Framing
- Translates volatility and block-bootstrap simulations into concrete `£` ranges (e.g., *"1-in-20 bad year outcome"* and historical crash drawdowns) alongside regime-based tranche sizing.

![Risk & Stress Framing](screenshots/risk.png)

---

### Status & Early Access
Currently in private live testing. A web-based version for UK retail investors is in development.

- **Want early beta access or have feature ideas?** Open an [Issue](../../issues) on this repository to share what you'd like to see supported.