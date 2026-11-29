# Screener Phase B — Filter Tabs & Taxonomy Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Make the screener's Technical and Financial filter tabs live (mode-aware), add Industry/Concepts/Exchange toolbar filters, a Tickers input, signal quick-chips, and the `Data:` source switch in the UI.

**Architecture:** Backend work is small because Phase A already merges enrichment keys into rows in `yf` mode and `_apply_filters` handles min/max + values[] on any row key: B1 adds 6 financial fields to the registry; B2 stores concept-plate membership per code (migration 0012 + loader); B3 teaches `_apply_filters` list-overlap matching and merges a `concepts` field; B4 is the single-file-SPA frontend (the only no-test-harness surface — verified by fixture-mode browser walkthrough per repo convention).

**Tech Stack:** Existing worker/API patterns; vanilla-JS SPA in `web/api/static/index.html` (state in `window.__scr`, persisted `localStorage.scrState`).

**Spec:** `docs/mockups/2026-09-29-screener-parity/FEATURE-GAP.md` §6 Phase B. Decisions baked in: `Data: Moomoo|YFinance` switch ships now (tabs depend on mode-awareness); Concepts storage via a `plates` jsonb array on `screener_universe` (loader already walks CONCEPT plates); Most-Active/Most-Volatile signals are sort presets, not filters (relative by nature — noted, not hidden).

## Global Constraints

- Offline tests only (FakeSupa/FakeMoomoo); frontend verified via fixture-mode browser walkthrough (`TA_STOCK_FIXTURES=1`) + screenshot.
- Missing data = absent keys; moo mode never serves yf-only fields (greyed in UI, deferred server-side — Phase A already does the server half).
- Commit style `feat(screener): …`; worker tests `cd web/worker && ../.venv/bin/python -m pytest tests -q`; API `cd web/api && ../.venv/bin/python -m pytest tests -q`.
- main.py carries concurrent WIP (lines ~1439+) — commit API edits via the temp-copy patch dance used in Phase A Tasks 7–8.

**File map:**
- Modify: `web/worker/tradingagents_worker/enrich_fields.py` (+6 financial fields), `universe_refresh.py` (plates collection), `web/api/tradingagents_api/main.py` (list-aware filters + concepts merge), `render.yaml`/`deploy/supabase/0012_universe_plates.sql` (new)
- Modify: `web/api/static/index.html` (modal tabs, toolbar, chips, src switch)
- Tests: `web/worker/tests/test_enrich_fields.py`, `test_universe_refresh.py`; `web/api/tests/test_api.py`

---

### Task B1: Registry — financial fields

Add to `YF_FIELDS`: `returnOnEquity→roe` (pct), `grossMargins→gross_margin` (pct), `operatingMargins→operating_margin` (pct), `profitMargins→net_margin` (pct), `revenueGrowth→revenue_growth` (pct), `earningsGrowth→eps_growth` (pct); labels in `FIELD_LABELS`. TDD: extend `test_registry_consistency` invariants (auto-pass) + add `test_financial_fields_present` asserting the 6 keys with `pct` transforms.

- [ ] Failing test → [ ] implement → [ ] green → [ ] commit `feat(screener): financial fields in enrichment registry`

### Task B2: Migration 0012 + loader concept membership

`deploy/supabase/0012_universe_plates.sql`: `alter table screener_universe add column if not exists plates jsonb not null default '[]'::jsonb;`. `universe_refresh.enumerate_universe` changes `seen: dict[str, str]` to `dict[str, list[str]]` (code → all plate names visited, first stays primary for the `plate` column) and upserts `plates` jsonb. TDD: extend `test_universe_refresh.py` FakeMoomoo so `US.PLTR` appears under two plates → assert `plates == ["Software", "Semis"]` and `plate == "Software"`.

- [ ] Failing test → [ ] migration + loader → [ ] green → [ ] commit `feat(screener): store all plate memberships (concepts) per code`

### Task B3: API — list-aware values[] filter + concepts merge

In `/api/screener` (yf-mode merge section): also fetch `plates` from `screener_universe` and set `row["concepts"] = [p for p in plates if p != row.get("plate")]`. In `_apply_filters` multi branch: if the row value is a list, match case-insensitive ANY-overlap. TDD: `test_concepts_filter_matches_list_membership` + `test_moo_mode_has_no_concepts_field`.

- [ ] Failing tests → [ ] implement → [ ] green → [ ] patch-dance commit `feat(screener): list-aware filters + concepts field for taxonomy filtering`

### Task B4: Frontend — tabs, taxonomy, switch, tickers, signals

`web/api/static/index.html`:
1. `window.__scr` gains `src: "moo"`, persisted; toolbar `Data: Moomoo ▾ / YFinance ▾` select → reload with `&src=`; header subtitle notes the active source + as-of stamps.
2. Modal Technical tab live: RSI 14 (min/max), SMA20/50/200 position (min/max), Perf W/M/Q/Y/YTD (min/max), Volatility W/M, Beta, ATR — from enrichment; disabled note in moo mode ("switch Data to YFinance").
3. Modal Financial tab live: Fwd P/E, PEG, P/S, P/C, P/FCF, EV/EBITDA, EV/Sales, ROA/ROE %, Current/Quick Ratio, LT Debt/Eq, Total Debt/Eq, Gross/Op/Net Margin %, Revenue/EPS growth %, Short Float %, Inst/Insider Own %, Analyst Recom, Target Price — same mode-aware pattern.
4. Toolbar: Industry select (facets of `plate`), Concepts select (facets of `concepts`), Exchange select (facets of `exchange`), Tickers input (comma list → symbol values[] filter) — all as standard chips.
5. Signal chips row: New High, New Low (existing bool filters), Oversold (rsi14 ≤ 30), Overbought (rsi14 ≥ 70), Unusual Volume (volume_ratio ≥ 2.5) — one-click add+apply.

Verification: fixture-mode walkthrough (submit form + screener clicks + screenshots): tabs render, filters apply, moo/yf greying flips, chips clear. Commit `feat(screener): live Technical/Financial tabs, taxonomy filters, data-source switch`.

---

## Self-Review

Spec §6 Phase B items 6–11 map to B1 (6), B7 (B4.2), B6 (B4.3), B8 (B4.4 + B2/B3), B14-signals (B4.5), B11 (B4.4). G14's sort-preset note (Most Active/Volatile) recorded here deliberately. Phase C owns deep links/presets/groups UI/sparklines; Phase D owns the pattern spike.
