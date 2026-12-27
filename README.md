# UK Multi-Asset ETF Pie — Quantitative Portfolio Dashboard

A personal quantitative research and portfolio monitoring application built in **Python** (`Tkinter` + `Matplotlib`), purpose-built for **GBP-denominated, London Stock Exchange (LSE) listed ETFs** (`CSP1.L`, `IITU.L`, `VWRP.L`, `VGOV.L`, `SGLN.L`, `IUFS.L`, `IHCU.L`, `IUES.L`, `IESU.L`, `IMEU.L`, `SMEA.L`, `ISF.L`, `CUKX.L`, `EMIM.L`).

> **Note:** This is a zero-code showcase repository containing application previews and architectural documentation. Source code and personal holdings data are maintained in a private repository as the quantitative engine is structured for future web commercialisation.

---

## Application Previews

### 1. Daily GBP Backtest & Cost Attribution (`Performance`)
![Performance Tab](screenshots/performance.png)
* **Realistic Execution Simulation:** Models daily GBP total returns net of ongoing charges figures (OCF) and bid-ask spread/transaction costs, using quarterly drift-band rebalancing and next-open execution.
* **Custom Date Controls & Zoom Presets:** Interactive `Chart Start` and `End` filters paired with one-click horizon presets (`1M`, `3M`, `6M`, `YTD`, `1Y`, `3Y`, `5Y`, `Max`).
* **Live Holdings Overlay & Cost Drag:** Overlays actual executed trades (`transactions.csv`) against the model curve and displays an all-in annual fund cost readout (`OCF %` and `£/yr`).

---

### 2. Geographic & Underlying Look-Through Overlap (`Where It Invests`)
![Where It Invests Tab](screenshots/wheremap.png)
* **True Underlying Exposure:** Unpacks multi-ETF pies using constituent look-through mappings to reveal true underlying company and sector concentrations alongside automatic `>5%` single-stock concentration warnings.
* **Global Heatmap Visualisation:** Displays regional and country-level capital weights across developed and emerging markets.

---

### 3. Buy-Only Deposit Allocator & Order Sizing (`Allocation`)
![Allocation Tab](screenshots/allocation.png)
* **Tax-Efficient Rebalancing:** Calculates **buy-only order allocations** for new cash deposits (zero sells), minimising spread drag and capital gains friction.
* **Broker Import & Fractional Sizing:** Supports whole or `0.01` fractional share sizing, Tranche 1 deployment splits, and direct CSV/clipboard paste imports from UK brokers (such as Trading 212).

---

## Core Quantitative & Risk Capabilities

* **Extended Historical Stitching (1999–2026):** Chains pre-inception index proxies with live LSE ETF prices and historical FX series (`DEXUSUK` / `GBPUSD=X` / `EURGBP=X`), automatically detecting and repairing 100x pence-to-pounds split artefacts with full audit logging.
* **Regime & Risk Monitor:** Tracks 60-day rolling correlation matrices, 20-day sleeve volatility, 1-year portfolio beta, 1-day 95% Value-at-Risk (VaR), and tranche deployment triggers.
* **Historical & Bootstrap Stress Testing:** Evaluates drawdown resilience across 27-year block-bootstrap simulations as well as one-click historical market shocks (**2008 GFC**, **2020 COVID Crash**, **2022 Rate Shock**).
* **Institutional Performance Metrics:** Computes CAGR, Annualised Volatility, Excess Sharpe Ratio, Maximum Drawdown, Empirical Deflated Sharpe Ratio (DSR), and Annualised Turnover.

---

## Architecture Overview

The application is engineered with a strict separation between the desktop presentation layer and the quantitative engine so that core analytics can be ported cleanly to a web backend:

| Layer | Responsibility |
| :--- | :--- |
| **Quantitative Engine** | Vectorised drift-band backtesting, inverse-volatility weighting, look-through overlap math, buy-only cash optimisation, and bootstrap/historical stress engines. |
| **Data & Audit Pipeline** | Multi-source historical stitching, automated pence/pound split cleaning, local caching, and transparent proxy audit logs. |
| **Desktop UI (`Tkinter`)** | Multi-tab analytical workspace with embedded `Matplotlib` visualisations, trade logging, and filtered 30-day market news feeds. |