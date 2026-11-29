# Screener Parity — Three-Way Gap Analysis: Portal vs moomoo vs Finviz

**Date:** 2026-09-29 · **Repo:** JoshuAI-888/TradingAgents (`product/portal-phase0`) · **Status:** PROPOSAL — awaiting owner approval. No code changed.

**Method.** Portal: code inventory of `web/api/static/index.html`, `main.py`, worker modules, migrations, `MEMORY.md`. Reference A (**moomoo.com/screener**, web, NZ region, logged out): default page, Add-Filter modal (3 tabs), Market/Exchange/Sector dropdowns, strategy hub + detail, Save-Screener gate. Reference B (**finviz.com/screener**, free tier, logged out): toolbar, filter groups (Descriptive 21, Fundamental 38, Technical 10, News, ETF), 17 view tabs, Signal dropdown, Order-by field list (~100 fields), pagination, Export gate; plus **finviz.com/groups** (breakdowns: group selector × 42 order-by metrics × 9 view tabs, aggregate table, performance-chart gallery). Screenshots in session artifacts.

Owner decisions baked in: **three-way merge** (one doc, unified gap list) · free-tier Finviz with **Elite noted separately** · **nightly yfinance enrichment + computed technicals** approved as the data path for Finviz-only fields.

Counts observed live: Finviz **11,681 total** (585 pages × 20); moomoo NZ **9,396**; portal universe **13,585 codes** (8,807 common stocks).

---

## 1. Reference A — moomoo.com/screener (web): feature inventory

### A. Page & navigation
A1 Global nav + search + language/theme. A2 Screener single-screen: toolbar → filter chips → table → pagination; Recommended Screeners rail. A3 Strategy hub `/screener/stock-strategies`: 22 cards (name, description, **plain-English "Applied Filters"**, top-3 previews). A4 Strategy detail pages: breadcrumb, "Selected:" chip list, Save Screener, **filter factors auto-added as table columns**. A5 Shareable per-strategy URLs (ad-hoc screener state NOT URL-encoded). A6 Back-to-top, Online Inquiry (login).

### B. Filter toolbar
B1 Market: **US/HK/CA/JP/AU/SG/MY/CN** (8). B2 Exchange multi-checkbox (US: NASDAQ/NYSE/AMEX/OTC). B3 Sector dropdown with **Industry** (fine-grained, alphabetical, multi-select) and **Concepts** tabs. B4 Watchlist Only (login). B5 Add Filter modal. B6 Save Screener (**login-gated**). B7 Unit-aware chips (0B~0B) with ⊖. B8 "Result: N stocks".

### C. Add-Filter modal
C1 Tabs Quotes/Technical/Financial, in-modal search, grouped list, ⓘ tooltips, Premium badges, Selected(n) rail, Cancel/Confirm. C2 Quotes 20 fields (Mkt Cap, Float Cap, Free Float, Shares Out, PE Static/TTM, PB, PS, P/CF, Vol Ratio, New High/Low, Price, %Chg, Bid/Ask %, Price/lot, Turnover, Volume, Turnover%, Range %). C3 Technical 6 (MA, EMA, KDJ, RSI, MACD, BOLL — configurable). C4 Financial: Fundamentals free (Net Profit ±GR, Revenue ±GR, Gross/Net Margin, Debt/Asset, ROE) + Premium groups (Profitability 13, Liquidity 5, Solvency 5, Efficiency 10, Growth 8, Cash Flow, Per Share 3).

### D. Table & E. execution
D1 Default cols: No., Symbol, Name, Price, %Chg, Chg, MktCap, Volume + Watchlist heart + Paper Trade. D2 Sortable headers, default %Chg desc. D3 **Preset factor columns auto-expand**. D4 Green/red coloring. D5 Rows → `/stock/{SYM}-US`; paper-trade deep links. D6 Numbered pagination, fixed 50/page. E1 **Full server-side execution, anonymous** (strategy pages apply complete filter sets). E2 Premium gating on web UI. E3 No export / column picker on web.

---

## 2. Reference B — finviz.com/screener (free tier): feature inventory

### B1. Page & navigation
Top nav: Home · Screener · Maps · Charts · News · **Groups** · Insider · Futures · Forex · Crypto · Portfolio · Calendar; global search (ticker/company/profile); **light/dark toggle**; Login / Sign up free; live market clock ("Markets Closed, Mon SEP 28, 11:56 PM ET"); Pricing; Help. Free tier = rotating ad banners + two recurring upsell modals ("Upgrade your Finviz Experience").

### B2. Toolbar
| Control | Options / behavior |
|---|---|
| **My Presets ▾** | preset picker (saved-screeners equivalent; full save is Elite) |
| **Order by ▾ + Asc/Desc ▾** | ~100 sortable fields: identity (Ticker, Company, Sector, Industry, Country, Index, Exchange, MktCap), valuation (P/E, Fwd P/E, PEG, P/S, P/B, P/C, P/FCF, Div Yield, Payout, EPS TTM, EPS est. next Q), growth (EPS gr this yr/next yr/past 3y/past 5y/next 5y/QoQ/YoY-TTM; Sales gr past 3y/5y/QoQ/YoY-TTM; EPS/Revenue Surprise), ownership (Shares Out, Float, Float/Out, Insider Own/Trans, Inst Own/Trans, Short Interest Share/Ratio/Level, Earnings Date, Latest News, IPO Date), profitability (ROA, ROE, ROIC, Current/Quick Ratio, LTDebt/Eq, Debt/Eq, Gross/Op/Net Margin, Analyst Recom., Target Price, Book Val/Share, Cash/Share, Dividend ± dates/growth), performance (W/M/Q/H/YTD/Y/3Y/5Y/10Y), technical (Beta, ATR14, Volatility W/M, 20/50/200-SMA relative, 50D High/Low rel., 52W High/Low rel. + range, ATH/ATL rel., RSI14, Avg Vol 3M, Rel Volume, Change %, Chg from Open %, Gap, Volume, OHLC, Prev Close), market (Employees, Income, Sales, EV, EV/EBITDA, EV/Sales, Optionable, Shortable), news (News URL/Title/Time, Daily Digest), **ETF family** (Tags, Holdings, AUM, Net Flows 1M/3M/YTD ± %, Ann. Return 1/3/5Y, Expense Ratio, Active/Passive, Asset Type, Type, Sector/Theme, Tracked Index) |
| **Signal ▾** | 36 signals: None, Top Gainers/Losers, New High/Low, Most Volatile, Most Active, Unusual Volume, Overbought, Oversold, Downgrades/Upgrades, Earnings Before/After, Recent Insider Buying/Selling, Major News + 20 chart-pattern signals (Horizontal S/R, TL Res/Sup, Wedge ±, Triangle ±, Channel ±, Double/Multiple Top/Bottom, H&S ±) |
| **Tickers [input]** | free-text ticker list filter (comma-separated) |
| **Filters ▲** | collapse/expand the whole filter panel |

### B3. Filter groups (tabbed: Descriptive | Fundamental | Technical | News | ETF | All)
- **Descriptive (21 + 1 Elite):** Exchange (AMEX/CBOE/NASDAQ/NYSE), Index (S&P 500, NASDAQ 100, DJIA, Russell 2000), Sector (11), Industry (~150 + "stocks only (ex-funds/shells)" specials), Country, Market Cap., Dividend Yield, **Short Float**, **Analyst Recom.**, Option/Short, Earnings Date, Average Volume, Relative Volume, Current Volume, **Trades (Elite only)**, Price $, Target Price, IPO Date, Shares Outstanding, Float, **Theme**, **Sub-theme**.
- **Fundamental (38):** P/E, Forward P/E, PEG, P/S, P/B · P/C, P/FCF, EV/EBITDA, EV/Sales, Dividend Growth · EPS gr This Year/Next Year/QoQ/TTM/Past 3Y · EPS gr Past 5Y/Next 5Y, Sales gr QoQ/TTM/Past 3Y · Sales gr Past 5Y, **Earnings & Revenue Surprise**, ROA, ROE, ROIC · Current Ratio, Quick Ratio, LTDebt/Eq, Debt/Eq, Gross Margin · Operating Margin, Net Margin, Payout Ratio, Insider Ownership, Insider Transactions · Institutional Ownership, Institutional Transactions.
- **Technical (10):** Performance, Performance 2, Volatility, **RSI (14)**, Gap · **Candlestick**, Beta, **ATR (14)**, After-Hours Close, After-Hours Change.
- **News** group + **ETF** group (Theme/Sub-theme + the ETF field family above; exact option lists to be captured at implementation).
- **Option style:** semantic buckets ("Under 20", "Over +5%", "Low (<15)", "Positive (>0)") + "Custom (Elite only)" — one dropdown per filter, no free-form numbers on free tier.

### B4. View tabs (17)
Overview (v=111) · Valuation (121) · Financial (161) · Ownership (131) · Performance (141) · Technical (171) · ETF (181) · ETF Perf (191) · Custom (151) · Charts (211) · Tickers (411) · Basic (311) · TA · News · Snapshot · Maps · Stats — each = a fixed column preset + purpose; **URL-encoded state** (`?v=…&f=cap_smallover,fa_pe_under20,ta_rsi_os30`) = shareable/bookmarkable screens.

### B5. Result header & table
"#1 / 11681 Total" · **Open in Compare** · **Save as Portfolio** · **Create Alert** · **Refresh: 3min | Off** · ← Page 1/585 → (20 rows/page). Table (Overview set): No. · signal icon · Ticker (colored by chg, hover → chart/news icons) · Company · Sector · Industry · Country · Market Cap · P/E · Price · Change % · Volume. Row click → `/quote` page. **Export = Elite-gated** (bottom-right, opens upsell dialog).

### B6. Groups (breakdowns — finviz.com/groups)
- **Group ▾:** Sector · Industry · **Industry (per-sector ×11)** · Country (U.S.-listed) · Capitalization.
- **Order By ▾:** 42 metrics (Name, MktCap, P/E, Fwd P/E, PEG, P/S, P/B, P/C, P/FCF, EV, EV/EBITDA, EV/Sales, Div Yield, EPS gr 3Y/5Y/next5Y, Sales gr 3Y/5Y, Short Int., ROA/ROE/ROIC, Current/Quick Ratio, LTDebt/Eq, Debt/Eq, Gross/Op/Net Margin, Analyst Recom., Perf W/M/Q/H/Y/YTD, Avg Vol, Rel Vol, Change %, Volume) + Asc/Desc.
- **View tabs:** Overview · Valuation · Financial · Performance · Custom · **Performance Chart** · **Spectrum** · Charts · Maps.
- **Overview table** (per group): No. · Name · **Stocks** · Market Cap · Dividend · P/E · Fwd P/E · PEG · LTDebt/Eq · Debt/Eq · **Float Short** · **Recom** · Change % · Volume — group-level aggregates, green/red colored, rows link into the screener.
- **Performance Chart:** horizontal bar-chart gallery per metric (1D/1W/1M/3M …), green/red.
- Spectrum/Maps: treemap-style heat views.

### B7. Elite-only (noted separately, per owner decision)
Real-time quotes, pre/post-market data (AH Close/Change filters), custom index/sector sets, Trades filter, custom bucket thresholds ("Custom"), saved screeners/My Presets persistence, **CSV/API export**, advanced charts + Similar-Charts, alerts UX, ad removal, performance. → **Treated as non-goals** for parity; a couple (alerts, export) the portal already beats.

---

## 3. Portal today (condensed)

- **Screener** (Market Pulse): US/HK; Watchlist-only + Include-ETFs; Add-Filter modal — Quotes tab live (20 fields), **Technical/Financial tabs present but disabled**; 22 moomoo-exact presets executed **server-side on moomoo's stock-screen** (proven numeric factor dictionary incl. RSI positional, new-low-10d, plateQuery); saved screeners CRUD (no login); 26-column catalog + staged column picker + drag-drop; per-column filter menus (min/max, facet multi-select w/ counts, bool); global sort; pagination 100–2000/page; **CSV/Excel export page|all (free, better than both references)**; full-universe loader (13,585 codes) + progress + 1–24h schedule; facets; skipped_filters honesty; loading overlays.
- **Breakdowns:** `/api/sectors` (INDUSTRY/CONCEPT/REGION/OTHER plates) + `/api/sectors/stocks` exist; UI = sector dropdown in Quotes picker + 11-SPDR heatmap on Market Pulse. No group-aggregate view.
- **Stock page:** 8 tabs (chart w/ drawing, orderflow, options, financials, consensus, company, news, community). **Unique:** analyze pipeline, decision ledger + settlements, candidate feed, spend/health, fixture mode, 35+46 tests.

---

## 4. UNIFIED GAP MATRIX (merged, prioritized)

Priority: **P0** = cheap/high-value, do first · **P1** = real work, high value · **P2** = later/optional. Sources: **M** = moomoo has it, **F** = Finviz has it. Data sources: `[moo]` existing moomoo endpoints/keys, `[yf]` nightly yfinance batch (approved), `[calc]` computed from stored klines/quotes, `[fe]` frontend-only.

### 4a. Filtering & toolbar
| # | Feature | M | F | Portal | Priority | How |
|---|---|---|---|---|---|---|
| G1 | Industry multi-select in screener toolbar | ✓ (Industry+Concepts tabs) | ✓ (Sector+Industry dropdowns) | only as column facet | **P0** | `[moo]` plateQuery proven in presets; plate_list → dropdown + counts |
| G2 | Concepts / thematic group filter | ✓ | ✓ (Theme/Sub-theme) | API only | **P0** | `[moo]` plate_class=CONCEPT |
| G3 | Exchange filter | ✓ | ✓ | stored, no UI | **P0** | `[moo]` universe.exchange |
| G4 | Index membership (S&P500/N100/DJIA/R2000) | — | ✓ | — | **P1** | `[yf]` or static lists; nightly batch |
| G5 | Country filter | — | ✓ | — | **P1** | `[yf]` (fast_info/profile) nightly |
| G6 | Short Float / Short Interest filters | — | ✓ | — | **P1** | `[yf]` (shortPercentOfFloat, sharesShort) |
| G7 | Institutional Ownership / Transactions | — | ✓ | — | **P1/P2** | `[yf]` instOwnership (trans ≈ not clean — note gap) |
| G8 | Insider Ownership / Transactions | — | ✓ | — | **P2** | `[yf]` partial quality — flag honestly |
| G9 | Analyst Recommendation filter | ✓ (consensus on stock page) | ✓ | — | **P1** | `[moo]` analyst-consensus (already integrated per-symbol; needs batch) or `[yf]` rec mean |
| G10 | Financial filter tab (P/E fwd, PEG, P/S, P/FCF, EV/EBITDA, margins, ROA/ROE/ROIC, ratios, growth, surprise) | ✓ (Premium) | ✓ (38 filters) | tab disabled; ~12 mapped | **P1** | `[moo]` extend factor dictionary + `[yf]` for fwd/PEG/surprise |
| G11 | Technical filter tab (SMA position, RSI, Perf windows, Volatility, ATR, Beta, Gap) | ✓ (6 indicators) | ✓ (10 filters) | tab disabled; RSI mapped | **P1** | `[calc]` from stored klines (SMA/RSI/ATR/perf/vol) + `[yf]` beta |
| G12 | Ticker-list input ("Tickers: NVDA,AAPL") | — | ✓ | — | **P0** | `[fe]`+`[moo]` filter by symbol set |
| G13 | Semantic bucket filter values (Under/Over/Positive) | ✓ | ✓ | free numeric min/max (better) | AHEAD | keep numeric; optionally add bucket shortcuts `[fe]` |
| G14 | Signal quick-filters (New High/Low ✓have, Unusual Volume, Most Active/Volatile, Oversold/Overbought, Upgrades/Downgrades, Earnings Before/After) | partial (New High/Low) | ✓ (36) | — | **P1** | `[calc]` volume/RSI/52w computable now; upgrades/downgrades + earnings dates = `[yf]`; chart-pattern signals = **not proposed** (needs pattern engine) |
| G15 | ETF-only fields (AUM, flows, expense ratio, tracked index) | — | ✓ | stock_type toggle only | **P2** | `[yf]` partial; only if ETF screening matters to you |
| G16 | More markets (CA/JP/SG/MY/CN) | ✓ | — | US/HK | deferred | entitlement risk (AU denied); probe later |
| G17 | Filter-state collapse panel | — | ✓ (Filters ▲) | — | **P0** | `[fe]` |
| G18 | AND/OR logic groups | — | — | — (neither has it) | P2 idea | differentiator if wanted |

### 4b. Views & data points (columns)
| # | Feature | M | F | Portal | Priority | How |
|---|---|---|---|---|---|---|
| V1 | **View tabs = fixed column presets** (Overview/Valuation/Financial/Ownership/Performance/Technical/Custom) | — | ✓ (17 tabs) | one fixed + manual picker | **P0** | `[fe]` column-set presets over the 26-col catalog |
| V2 | ~30 new data points (Fwd P/E, PEG, P/S, P/FCF, EV/EBITDA, ROIC, Current/Quick Ratio, LTDebt/Eq, Target Price, Beta, ATR, Volatility W/M, Perf W/M/Q/Y/YTD, 52W position, Short Float, Inst/Insider Own, Country, Index, Employees, Recom., Earnings Date, Float/Out) | partial | ✓ | 26 cols (no fwd/PEG/beta/short/inst/country) | **P1** | `[yf]` nightly batch → new jsonb fields in screener_quotes; `[calc]` technicals from klines; `[moo]` target price via analyst-consensus |
| V3 | Sparklines / 52w-range position mini-viz per row | — | (Elite charts; free rows have icons) | — | **P1** | `[calc]` inline SVG from stored klines |
| V4 | News headline/time column in screener | — | ✓ (Latest News) | — | **P2** | `[moo]` find-news per symbol — batch cost; defer |
| V5 | Preset factor columns auto-expand | ✓ | n/a | — | **P0** | `[fe]` |
| V6 | Conditional red/green cells | ✓ | ✓ | — | **P0** | `[fe]` |
| V7 | ⓘ metric tooltips | ✓ | (Help KB) | — | **P0** | `[fe]` |
| V8 | Unit-aware filter inputs | ✓ | (buckets) | plain numbers | **P0** | `[fe]` |
| V9 | In-modal search + Selected rail | ✓ | — | — | **P0** | `[fe]` |
| V10 | Summary stats bar (▲/▼, avg %chg) | — | (via Groups) | — | **P0** | `[fe]` client-side |
| V11 | Plain-English "Applied Filters" on presets | ✓ | — | tooltips only | **P0** | `[fe]` |
| V12 | **URL deep links** for screener state + presets | partial (preset pages) | ✓ (`?v=&f=`) | localStorage only | **P0** | `[fe]` hash encoding |
| V13 | Rows-per-page ≥ 20 + numbered pager | ✓ (50 fixed) | ✓ (20 fixed) | 100–2000 (better) | AHEAD | — |
| V14 | My Presets dropdown in toolbar | (Save login-gated) | ✓ | saved screeners (no login, better) | AHEAD | add toolbar dropdown `[fe]` |
| V15 | Export CSV/Excel | — | Elite-gated | ✓ free | AHEAD | — |
| V16 | Light/dark theme toggle | — | ✓ | dark only | **P2** | `[fe]` |
| V17 | Paper-trade links, Open in Compare, Save as Portfolio | ✓ | ✓ | — | N/A | brokerage-adjacent; out of scope |

### 4c. Breakdowns (Groups)
| # | Feature | M | F | Portal | Priority | How |
|---|---|---|---|---|---|---|
| B1 | Groups page: Sector / Industry / per-sector Industry / Country / Capitalization | — | ✓ | API only (plate_list + members) | **P1** | `[moo]`+`[yf]`+`[calc]` aggregates over stored universe |
| B2 | Group aggregate table (Stocks, ΣCap, avg Div, P/E, Fwd P/E, PEG, Debt/Eq, Float Short, Recom, avg %chg, ΣVol) | — | ✓ | — | **P1** | same |
| B3 | Performance bar-chart gallery per group × period | — | ✓ | 11-SPDR heatmap tiles (smaller scope) | **P1** | `[calc]` |
| B4 | Treemap / spectrum heatmap (market-wide) | — | ✓ (Maps) | SPDR-only heatmap | **P2** | `[calc]` treemap by cap × chg |
| B5 | Drill-through group row → pre-filtered screener | — | ✓ (rows link) | — | **P1** | `[fe]` |

### 4d. Ecosystem
| # | Feature | M | F | Portal | Priority | How |
|---|---|---|---|---|---|---|
| E1 | Create Alert on screen | app-only | Elite | — | **P2** | blocked on notification channel (email digest = cheapest) |
| E2 | Refresh cadence selector on results | — | Elite (3min) | 1–24h loader schedule | AHEAD | — |
| E3 | Saved screeners w/o login | login-gated | Elite | ✓ | AHEAD | — |
| E4 | Live streaming quotes | WS app | Elite | static + hourly | out of scope | WS POC exists unwired |
| E5 | Light ads / upsells | — | heavy | none | AHEAD | — |

---

## 5. Feasibility verdict (data availability)

| Cluster | Path | Verdict |
|---|---|---|
| G1/G2/G3 taxonomy + exchange | existing plate APIs + stored exchange | ✅ have today |
| V2 data points (approved nightly batch) | **yfinance**: forward P/E, PEG, P/S, P/FCF(f), beta, short%float, shares short, instOwn, insiderOwn(partial), country, employees, earnings dates, target price(+/− moomoo consensus), rec mean, dividend dates/growth, float/out, index membership. **Computed**: perf W/M/Q/Y/YTD, volatility W/M, SMA20/50/200 position, 52W position, RSI14, ATR14, rel/avg volume from stored klines + quotes | ✅ reachable; batch job chunked + cached; honest-quality column for partial fields (insider trans, surprise) |
| G10/G11 filter tabs | moomoo dictionary extension (proven technique) + computed technicals + yfinance fields, executed Python-side via existing `_apply_filters` (skip-semantics kept) | ✅ reachable; M effort; contract tests |
| G14 signals | computable set (new high/low, unusual volume, most active/volatile, RSI OB/OS) now; upgrades/downgrades + earnings-date via yfinance; **chart patterns NOT proposed** | ✅ partial by design |
| 4c breakdowns | stored universe + plate mapping + batch fields | ✅ all local |
| V1/V5/V6/V7/V8/V9/V10/V11/V12/G12/G17 | frontend only | ✅ no data needed |
| ETF fields, news column, more markets, chart patterns, real-time | vendor limits / heavy batch / entitlement | ⚠️ P2/defer or out |

First-run batch cost note: 13.5k symbols × yfinance ≈ chunked hours-long nightly job (runs fine on Render cron; incremental afterwards). Technicals: same nightly job reads stored/pre-fetched klines; moomoo rate budget (30/min/path) means kline backfill ≈ 7.5h worst case once, or use yfinance history in the same batch.

---

## 5b. Data-source mode & sync (owner decision, 2026-09-29)

**Decision:** keep both column mechanics (view-tab presets **and** the free column picker / Custom tab), and solve source skew with an explicit **data-source mode switch** rather than trying to blend feeds invisibly.

**The sync reality:** moomoo snapshot quotes (delayed, loader-refreshed on a 1–24h schedule) and nightly yfinance fundamentals can never be tick-synchronous, and they don't need to be — screener fundamentals are slow-moving. What we commit to instead:

1. **One mode at a time, never blended silently.** Toolbar switch: **`Moomoo`** (strict) shows only moomoo-carried fields + locally computed technicals; **`YFinance enriched`** additionally enables the `[yf]` columns/filters. A field unavailable in the active mode is hidden in tables and greyed in filter menus with a tooltip ("requires YFinance mode"), never shown as a stale zero.
2. **Per-store `as_of` + staleness badges.** `screener_quotes` already carries the moomoo as-of; the new enrichment store carries its own fetch timestamp. Column headers / summary bar show "yf: 14h ago" style stamps; filters warn (not fail) when a batch is stale.
3. **Chained refresh to minimize skew.** The worker already emits universe-refresh completion events — the yfinance batch is triggered right after the moomoo loader finishes (same nightly cycle), so both stores describe the same trading day.
4. **Provenance stays visible** in column headers (the `[yf]`/`[calc]`/`[moo]` tags from the mockups) regardless of mode.
5. Mode is part of saved-screener state and deep links, so a shared screen reproduces exactly.

Fields available in **both** modes: the 26 current columns, computed technicals (perf W/M/Q/H/Y/YTD, volatility, SMA position, RSI14, ATR14, avg/relative volume — from stored moomoo klines), sector/industry (moomoo plates). **Moomoo-only mode adds:** nothing new (it is today's portal + computed technicals). **YFinance mode adds:** ~25 fields (§5 table).

## 5c. Groups "Order By" — Finviz's 42 metrics vs what we can serve (owner asked 2026-09-29: "full 42 where possible; tell me what's missing")

Legend: ✅ fully possible · 🟡 approximation/definition differs · ❌ not available without heavy per-symbol statement pulls. Source tags per §5.

| Finviz group metric | Status | How |
|---|---|---|
| Name | ✅ | trivial |
| Market Capitalization | ✅ | `[moo]` total_market_val |
| Price/Earnings | ✅ | `[moo]` pe_ratio |
| Forward Price/Earnings | ✅ (yf mode) | `[yf]` forwardPE |
| PEG | ✅ (yf mode) | `[yf]` trailingPegRatio |
| Price/Sales | ✅ (yf mode) | `[yf]` priceToSalesTrailing12Months |
| Price/Book | ✅ | `[moo]` pb_ratio |
| Price/Cash | ✅ (yf mode) | `[yf]` totalCashPerShare-derived |
| Price/Free Cash Flow | ✅ (yf mode) | `[yf]` freeCashflow vs market cap |
| Enterprise Value | ✅ (yf mode) | `[yf]` enterpriseValue |
| EV/EBITDA | ✅ (yf mode) | `[yf]` enterpriseToEbitda |
| EV/Sales | ✅ (yf mode) | `[yf]` enterpriseToRevenue |
| Dividend Yield | ✅ | `[moo]` dividend_ratio_ttm |
| EPS growth past 3 years | 🟡 | `[yf]` annual income statements (4y history) → 3y EPS growth; extra batch call/symbol |
| EPS growth past 5 years | ❌ | neither yf (4y max history) nor moomoo statements reach 5 clean years — omit, or approximate with `[yf]` earningsGrowth (labeled) |
| EPS growth next 5 years | 🟡 | `[yf]` growth = analyst consensus estimate (it is an estimate, labeled as such) |
| Sales growth past 3 years | 🟡 | same as EPS 3y — `[yf]` annual revenue, 3y computable |
| Sales growth past 5 years | ❌ | same 5y limitation — omit or label approximation |
| Short Interest Share | ✅ (yf mode) | `[yf]` sharesShort |
| Return on Assets | ✅ | `[yf]` returnOnAssets (moomoo ROA TTM id also exists) |
| Return on Equity | ✅ | `[moo]` 4110 / `[yf]` returnOnEquity |
| Return on Invested Capital | ❌ | no clean yf field; computing ROIC needs NOPAT + invested capital from statements (definitional minefield) — recommend omit |
| Current Ratio | ✅ (yf mode) | `[yf]` currentRatio |
| Quick Ratio | ✅ (yf mode) | `[yf]` quickRatio |
| LT Debt/Equity | 🟡 | `[yf]` longTermDebt + equity from balance sheet (computed, not a first-class field) |
| Total Debt/Equity | ✅ | `[yf]` debtToEquity, or exactly converted from `[moo]` debt-to-asset: D/E = DA/(1−DA) |
| Gross Margin | ✅ | `[moo]` 4108 / `[yf]` grossMargins |
| Operating Margin | ✅ | `[moo]` TTM factor / `[yf]` operatingMargins |
| Net Profit Margin | ✅ | `[moo]` 4107 / `[yf]` profitMargins |
| Analyst Recommendation | ✅ | `[yf]` recommendationMean now; `[moo]` analyst-consensus as premium-quality upgrade (batch cost noted) |
| Performance (Week) | ✅ | `[calc]` from stored klines |
| Performance (Month) | ✅ | `[calc]` |
| Performance (Quarter) | ✅ | `[calc]` |
| Performance (Half Year) | ✅ | `[calc]` |
| Performance (Year) | ✅ | `[calc]` |
| Performance (Year To Date) | ✅ | `[calc]` |
| Average Volume (3 Month) | ✅ | `[calc]` from daily klines |
| Relative Volume | ✅ | `[moo]` volume_ratio (definition ≈ Finviz's; labeled) |
| Change % | ✅ | `[moo]` pct_change |
| Volume | ✅ | `[moo]` volume |

**Net answer: 33 of 40 captured metrics fully possible, 4 approximations (labeled), 3 not offered** (EPS growth past 5y, Sales growth past 5y, ROIC) unless you accept heavy per-symbol statement pulls with weaker data quality. Note: my live capture recorded 40 of Finviz's 42 order-by options — the remaining 2 (if any) get confirmed and added at implementation time; they are almost certainly in the ✅ categories above.



## 6. Merged plan (re-ordered per owner decision 2026-09-29: **data → filter tabs → UX**)

**Phase A — data foundation (ships first):**
1. Nightly yfinance enrichment batch (~25 fields, chunked, incremental after first run; quality-flagged; triggered by the worker's universe-refresh completion event per §5b).
2. Computed technicals over stored klines: perf W/M/Q/H/Y/YTD, volatility W/M, SMA20/50/200 position, RSI14, ATR14, avg/relative volume (+ one-time kline backfill job — also feeds the pattern spike in §6b).
3. **Source-mode switch** (Moomoo-complete vs YFinance-complete): provenance tags, as-of stamps, staleness badges, per-mode field availability (§5b).
4. Groups aggregate API (Stocks/ΣCap/avg multiples per group over the stored universe — serves the Breakdowns UI in Phase C and the 42-metric table in §5c).
5. Provenance/as-of schema in `screener_quotes`/new `screener_enrichment` store + contract tests per batched field.

**Phase B — filter tabs & taxonomy (all mode-aware):**
6. **Financial tab live**: existing 12 moomoo mappings + dictionary extension + yf-sourced fields (fwd P/E, PEG, P/S, P/FCF, ratios…) — unavailable-in-mode fields greyed.
7. **Technical tab live**: computed SMA/RSI/ATR/perf/volatility + moomoo indicator mappings (MA/EMA/MACD/KDJ/BOLL via the proven positional-query technique).
8. Industry + Concepts + Exchange toolbar filters (plate/exchange data in hand).
9. Index membership, Country, Short Float, Analyst Recom. filters (batch fields).
10. Computable signals as one-click quick filters: New High/Low (have), Unusual Volume, Most Active/Volatile, Overbought/Oversold (RSI).
11. Free-text **Tickers** input.

**Phase C — UX parity & Breakdowns UI:**
12. View-tab column presets (Overview/Valuation/Financial/Ownership/Performance/Technical) **plus** the existing free column picker as "Custom" — owner decision: keep both.
13. Groups/Breakdowns page: group selector (Sector/Industry/Industry-within-sector ×11/Country/Capitalization), aggregate table with drill-through, performance bar gallery, treemap (optional).
14. Preset factor auto-columns · red/green coloring · ⓘ tooltips · unit-aware inputs · in-modal search + Selected rail · summary stats bar · plain-English "Applied Filters" · filter-panel collapse · deep-linkable state · toolbar My-Presets dropdown · sparklines.

**Phase D — spike, then optional:** chart-pattern signals — see §6b methodology; ship nothing until the acceptance gate passes.
**Later / needs decisions:** alerts (notification channel), news column, light theme, ETF fields, more markets.

**Explicit non-goals:** paper-trade/compare/portfolio links, login/multi-user, moomoo watchlist sync, real-time streaming, extra markets (probe separately).

Each phase ships independently behind the existing test suite (contract tests per new field/factor; fixture-mode browser walkthrough per round).

---

## 6b. Chart-pattern spike — methodology, accuracy expectations, acceptance gate (owner asked 2026-09-29)

**Honest confidence statement up front:** I am **high-confident** we can implement faithful *detection* of geometric patterns (they are precisely specifiable rules over price pivots). I am **low-confident — deliberately, until measured — that detections carry predictive edge**; the academic record on classical chart patterns is mixed (e.g., Lo, Mamaysky & Wang 2000 found only weak incremental returns), and Finviz publishes no accuracy figures. The spike's whole purpose is to replace my low confidence with measured numbers before anything ships.

**Methodology:**
1. **Scope:** the 5 pattern families that are formally definable, mirroring Finviz's set — Horizontal S/R, Channel (up/down), Double Top/Bottom, Triangle (ascending/descending), Wedge, Head & Shoulders ±inverse. (Total ~12 named variants.)
2. **Formal definitions first:** each pattern written as deterministic geometric rules over ZigZag/pivot points on daily OHLC — e.g. Double Top: two pivot highs within ε% (default 3%) and ≥N bars apart (default 20), intervening trough ≥ d% below both, signal on neckline close-through; every ε/N/d recorded per pattern.
3. **Data:** daily klines for a representative universe (S&P 500 + top-liquid non-index names, ~700 symbols × 2–3 years) — fetched once by the Phase-A kline backfill, so no new infrastructure.
4. **Backtest harness:** run each detector across all history; every detection yields a label at bar *t*; measure forward returns at 5/10/20/40 trading days, and compare against the same-period all-symbol distribution (the "random baseline") → median spread, hit rate, n per pattern, plus failure mode (how often the pattern "fails" immediately).
5. **Acceptance gate (agreed before the spike runs):** a pattern ships only if its median forward-return spread vs baseline is ≥ a margin we set together (proposal: >25 bps at 10 days with n ≥ 200 detections) and detection precision is stable across two halves of the sample. **If nothing clears the bar, the honest result is "no shippable edge" and we stop there.**
6. **Product framing regardless of edge:** even weak-edge patterns can ship as *labeled candidate screens* (like Finviz's filters, with an "unvalidated heuristic" disclosure) — that's an owner decision after seeing the numbers.
7. **Cost:** detection is trivial CPU (numpy over pivots); the real cost is the one-time kline backfill (already budgeted in Phase A). Spike size: 1–2 sessions for 3 patterns + harness + preliminary stats on ~700 symbols; remaining variants only if the first three clear the gate.

---

## 7. Mockups

Same folder:
- `mockup.html` — 4 moomoo-informed views (upgraded screener, enabled Add-Filter modal, **Breakdowns**, preset deep-link page).
- `mockup-finviz.html` — Finviz-informed views: view-tab column presets, grouped filter bar with enriched `[yf]`/`[calc]`-tagged filters, signal quick-filters, ticker-list input, deep-link bar, sparkline column, groups-aggregate table.
