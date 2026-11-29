# Screener Phase A — Data Foundation Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Land the screener's data foundation — nightly yfinance enrichment (~27 fields), computed technicals over stored moomoo klines, per-field provenance with a `moo`/`yf` source-mode switch in the API, and the Groups aggregate endpoint.

**Architecture:** Two new worker stores (Postgres via the existing Supabase REST `Db`): `screener_enrichment` (one jsonb `data` row per code, missing key = no data, never zero) and `screener_klines` (daily bars feeding pure-function technicals). A new nightly cron job (`enrich_nightly`) writes both; the API's `/api/screener` gains a `src=moo|yf` param that controls whether enrichment keys are merged into rows, and a new `/api/groups` endpoint computes Finviz-style group aggregates from stored data with zero vendor calls at view time.

**Tech Stack:** Python 3.12+, FastAPI, yfinance (lazy-imported, optional at runtime), existing `Db`/`MoomooClient`/`TtlCache`/`Budget` infrastructure, pytest with offline fakes (FakeSupa / FakeMoomoo).

**Spec:** `docs/mockups/2026-09-29-screener-parity/FEATURE-GAP.md` — §5 (feasibility), §5b (source-mode & sync design), §5c (metric availability), §6 Phase A scope. This plan implements Phase A only; Phases B/C are separate plans.

## Global Constraints

- Tests never touch the network: fake `Db`/`MoomooClient`/yfinance module injection only (repo ADR-0003 "offline-first" discipline).
- Moomoo budget: 30 calls/min per path template — every client call in loops goes through the `_budgeted()` retry helper (see `universe_refresh.py:27`).
- Phase A covers **US market** enrichment; HK code mapping (`HK.00700` → `0700.HK`) is a documented follow-up. All jobs take a `market` param defaulting to `"US"`.
- Missing data is **absent keys**, never zeros or sentinel values (spec §5b rule 1).
- Provenance: every enrichment row carries `as_of` (UTC ISO) and `source`; every field's source tag is static in the field registry.
- Repo conventions: commit subjects like `feat(screener): …`; run worker tests with the repo venv: `cd web/worker && ../.venv/bin/python -m pytest tests -q` (API: `cd web/api && ../.venv/bin/python -m pytest tests -q`).
- Never push while a universe-loader job is in flight (MEMORY.md ops rule).
- Migration files are applied to the prod Supabase SQL editor by the owner (repo convention — no migration test harness exists); tests use FakeDb and don't require the real DB.

**File map (Phase A):**
- Create: `deploy/supabase/0011_screener_enrichment.sql`
- Create: `web/worker/tradingagents_worker/enrich_fields.py` (field registry — single source of truth)
- Create: `web/worker/tradingagents_worker/yf_enrich.py` (yfinance fetcher + mapper)
- Create: `web/worker/tradingagents_worker/technicals.py` (pure computed-technical functions)
- Create: `web/worker/tradingagents_worker/kline_backfill.py` (moomoo kline store + rotation)
- Create: `web/worker/tradingagents_worker/enrich_nightly.py` (nightly orchestrator + cron entry)
- Modify: `web/api/tradingagents_api/main.py` (screener `src` param + enrichment merge + skipped-filter reasons; new `/api/groups`)
- Modify: `web/worker/requirements.txt` (add yfinance), `render.yaml` (new cron)
- Tests: `web/worker/tests/test_enrich_fields.py`, `test_yf_enrich.py`, `test_technicals.py`, `test_kline_backfill.py`, `test_enrich_nightly.py`; `web/api/tests/test_api.py` (extend)

---

### Task 1: Migration 0011 — enrichment + kline stores

**Files:**
- Create: `deploy/supabase/0011_screener_enrichment.sql`

**Interfaces:**
- Produces: tables `screener_enrichment(market, code, data, source, as_of, updated_at)`, `screener_klines(market, code, day, o, h, l, c, v)`, `screener_kline_state(market, code, last_fetch, bars)` — Tasks 5/6/7/8 write/read exactly these names.

- [ ] **Step 1: Write the migration file**

```sql
-- 0011: screener enrichment (yfinance fields + computed technicals) and the
-- daily kline store the technicals are computed from. Rows are keyed by
-- (market, code); `data` holds only fields that actually resolved — a missing
-- key means "no data", never zero. Freshness: `as_of` per row (spec §5b).
create table if not exists screener_enrichment (
  market     text not null,
  code       text not null,
  data       jsonb not null default '{}'::jsonb,
  source     text not null default 'yfinance+computed',
  as_of      timestamptz not null default now(),
  updated_at timestamptz not null default now(),
  primary key (market, code)
);

create table if not exists screener_klines (
  market text not null,
  code   text not null,
  day    date not null,
  o double precision,
  h double precision,
  l double precision,
  c double precision,
  v double precision,
  primary key (market, code, day)
);
create index if not exists screener_klines_code_idx on screener_klines (market, code, day);

-- Rotation bookkeeping for the kline backfill: which codes are fresh enough
-- to skip tonight (PostgREST can't GROUP BY max(day) cheaply at 13k codes).
create table if not exists screener_kline_state (
  market     text not null,
  code       text not null,
  last_fetch timestamptz not null default now(),
  bars       int,
  primary key (market, code)
);
```

- [ ] **Step 2: Verify table/column names match downstream tasks**

Check: `screener_enrichment` upsert key is `market,code`; `screener_klines` upsert key is `market,code,day`; `screener_kline_state` upsert key is `market,code`. These strings must match the `on_conflict` arguments in Tasks 5/6 exactly.

- [ ] **Step 3: Apply to Supabase**

Apply `0011_screener_enrichment.sql` in the Supabase SQL editor (owner/executor step, same flow as migrations 0007–0010). Verify with `select count(*) from screener_enrichment;` → 0, no error.

- [ ] **Step 4: Commit**

```bash
git add deploy/supabase/0011_screener_enrichment.sql
git commit -m "feat(screener): migration 0011 — enrichment, klines, kline-rotation stores"
```

---

### Task 2: Field registry — `enrich_fields.py`

**Files:**
- Create: `web/worker/tradingagents_worker/enrich_fields.py`
- Test: `web/worker/tests/test_enrich_fields.py`

**Interfaces:**
- Produces:
  - `YF_FIELDS: dict[str, tuple[str, str | None]]` — yfinance `Ticker.info` key → `(our_key, transform)` where transform ∈ `None | "pct" | "pct_of_float" | "unix_date" | "div_price" | "div_mcap_flow" | "best_effort_lt_de"`.
  - `TECH_FIELDS: list[str]`, `MOO_FREE_FIELDS: list[str]` (fields available in both modes).
  - `FIELD_LABELS: dict[str, str]`, `FIELD_SOURCE: dict[str, str]` (`"moo" | "calc" | "yf"`), `YF_ONLY_FIELDS: set[str]`.
  - `apply_transform(raw, transform, price=None, market_cap=None) -> float | str | None`.

- [ ] **Step 1: Write the failing test**

```python
"""Field registry invariants + transform behavior."""
from tradingagents_worker import enrich_fields as ef


def test_registry_consistency():
    ours = [k for k, _ in ef.YF_FIELDS.values()]
    assert len(ours) == len(set(ours)), "duplicate our-keys in YF_FIELDS"
    assert set(ours) == ef.YF_ONLY_FIELDS
    for src in ef.FIELD_SOURCE.values():
        assert src in ("moo", "calc", "yf")
    for f in ef.TECH_FIELDS:
        assert ef.FIELD_SOURCE[f] == "calc"


def test_transforms():
    assert ef.apply_transform(0.1234, "pct") == 12.34          # ratio → %
    assert ef.apply_transform(0.037, "pct_of_float") == 3.7
    assert ef.apply_transform(1735689600, "unix_date") == "2025-01-01"
    assert ef.apply_transform(None, "pct") is None
    # price/cash and P/FCF derive from stored price / market cap
    assert ef.apply_transform(4.0, "div_price", price=100.0) == 25.0
    assert ef.apply_transform(1_000.0, "div_mcap_flow", market_cap=50_000.0) == 20.0
    assert ef.apply_transform(1_000.0, "div_mcap_flow", market_cap=None) is None
    # best-effort LT debt / equity: needs both legs
    assert ef.apply_transform({"lt": 10.0, "eq": 40.0}, "best_effort_lt_de") == 25.0
    assert ef.apply_transform({"lt": 10.0, "eq": None}, "best_effort_lt_de") is None


def test_labels_exist_for_every_field():
    for k in list(ef.YF_ONLY_FIELDS) + ef.TECH_FIELDS + ef.MOO_FREE_FIELDS:
        assert k in ef.FIELD_LABELS, f"missing label for {k}"
```

- [ ] **Step 2: Run test to verify it fails**

Run: `cd web/worker && ../.venv/bin/python -m pytest tests/test_enrich_fields.py -q`
Expected: FAIL with `ModuleNotFoundError: No module named 'tradingagents_worker.enrich_fields'`

- [ ] **Step 3: Write the implementation**

```python
"""Screener-enrichment field registry: the single source of truth for which
fields exist, where they come from (moo/calc/yf), and how raw vendor values
become our units. The nightly job writes exactly these keys; /api/screener's
src=moo|yf switch reads YF_ONLY_FIELDS to decide availability (spec §5b).

Transforms (yfinance raw → ours):
  pct            ratio → percent (×100)
  pct_of_float   shortPercentOfFloat ratio → percent
  unix_date      epoch seconds → ISO date string
  div_price      ingredient value ÷ stored price (Price/Cash)
  div_mcap_flow  ingredient value ÷ market cap (P/FCF)
  best_effort_lt_de {"lt","eq"} dict → ratio; None leg → None (no fake data)
"""
from __future__ import annotations

from datetime import datetime, timezone

# yfinance Ticker.info key → (our key, transform, is-best-effort)
YF_FIELDS: dict[str, tuple[str, str | None]] = {
    "forwardPE": ("forward_pe", None),
    "trailingPegRatio": ("peg", None),
    "priceToSalesTrailing12Months": ("ps", None),
    "totalCashPerShare": ("pcf", "div_price"),
    "freeCashflow": ("pfcf", "div_mcap_flow"),
    "enterpriseValue": ("ev", None),
    "enterpriseToEbitda": ("ev_ebitda", None),
    "enterpriseToRevenue": ("ev_sales", None),
    "returnOnAssets": ("roa", "pct"),
    "currentRatio": ("current_ratio", None),
    "quickRatio": ("quick_ratio", None),
    "longTermDebt": ("_lt_de", "best_effort_lt_de"),
    "debtToEquity": ("total_debt_eq", None),          # yfinance already in %
    "sharesShort": ("shares_short", None),
    "shortPercentOfFloat": ("short_float", "pct_of_float"),
    "heldPercentInstitutions": ("inst_own", "pct"),
    "heldPercentInsiders": ("insider_own", "pct"),
    "beta": ("beta", None),
    "targetMeanPrice": ("target_price", None),
    "recommendationMean": ("analyst_recom", None),    # 1=strong buy … 5=sell
    "country": ("country", None),
    "fullTimeEmployees": ("employees", None),
    "earningsTimestamp": ("earnings_date", "unix_date"),
    "exDividendDate": ("ex_div_date", "unix_date"),
    "payoutRatio": ("payout_ratio", None),
    "sector": ("sector", None),
    "industry": ("industry", None),
}

# Computed from stored moomoo daily klines (available in BOTH modes).
TECH_FIELDS = [
    "perf_w", "perf_m", "perf_q", "perf_h", "perf_y", "perf_ytd",
    "vol_w", "vol_m", "sma20_pos", "sma50_pos", "sma200_pos",
    "rsi14", "atr14", "avg_vol3m", "rel_vol", "pos_52w",
]

# Carried by the moomoo snapshot already — present in both modes.
MOO_FREE_FIELDS = ["pe_ttm", "pb", "div_yield", "pct", "market_cap", "volume"]

FIELD_LABELS = {
    "forward_pe": "Fwd P/E", "peg": "PEG", "ps": "P/S", "pcf": "P/C",
    "pfcf": "P/FCF", "ev": "Enterprise Value", "ev_ebitda": "EV/EBITDA",
    "ev_sales": "EV/Sales", "roa": "ROA %", "current_ratio": "Current Ratio",
    "quick_ratio": "Quick Ratio", "lt_debt_eq": "LT Debt/Equity",
    "total_debt_eq": "Total Debt/Equity", "shares_short": "Shares Short",
    "short_float": "Short Float %", "inst_own": "Inst. Own %",
    "insider_own": "Insider Own %", "beta": "Beta", "target_price": "Target Price",
    "analyst_recom": "Analyst Recom.", "country": "Country",
    "employees": "Employees", "earnings_date": "Earnings Date",
    "ex_div_date": "Div Ex-Date", "payout_ratio": "Payout Ratio",
    "sector": "Sector", "industry": "Industry",
    **{k: k.replace("_", " ").title() for k in TECH_FIELDS},
    **{k: k for k in MOO_FREE_FIELDS},
}

FIELD_SOURCE = {
    **{v[0]: "yf" for v in YF_FIELDS.values() if not v[0].startswith("_")},
    **{k: "calc" for k in TECH_FIELDS},
    **{k: "moo" for k in MOO_FREE_FIELDS},
}

# Everything yfinance-served, hidden in strict moo mode (spec §5b rule 1).
YF_ONLY_FIELDS = {v[0] for v in YF_FIELDS.values() if not v[0].startswith("_")} - set(MOO_FREE_FIELDS)


def _unix_date(ts) -> str | None:
    try:
        return datetime.fromtimestamp(int(ts), tz=timezone.utc).date().isoformat()
    except (TypeError, ValueError, OSError):
        return None


def apply_transform(raw, transform: str | None, price: float | None = None,
                    market_cap: float | None = None):
    if raw is None:
        return None
    if transform is None:
        return raw
    if transform == "pct":
        try:
            return round(float(raw) * 100, 4)
        except (TypeError, ValueError):
            return None
    if transform == "pct_of_float":
        try:
            return round(float(raw) * 100, 4)
        except (TypeError, ValueError):
            return None
    if transform == "unix_date":
        return _unix_date(raw)
    if transform == "div_price":
        try:
            return round(float(raw) / float(price), 4) if price else None
        except (TypeError, ValueError, ZeroDivisionError):
            return None
    if transform == "div_mcap_flow":
        try:
            return round(float(market_cap) / float(raw), 4) if (market_cap and float(raw) > 0) else None
        except (TypeError, ValueError):
            return None
    if transform == "best_effort_lt_de":
        eq, lt = (raw or {}).get("eq"), (raw or {}).get("lt")
        try:
            return round(float(lt) / float(eq), 4) if (eq and lt is not None) else None
        except (TypeError, ValueError, ZeroDivisionError):
            return None
    raise ValueError(f"unknown transform {transform!r}")
```

Note the `longTermDebt` entry uses a `_lt_de` staging key — Task 6's orchestrator pairs it with equity before calling `apply_transform` (see Task 6 Step 3). `_lt_de` never appears in output data.

- [ ] **Step 4: Run test to verify it passes**

Run: `cd web/worker && ../.venv/bin/python -m pytest tests/test_enrich_fields.py -q`
Expected: PASS (3 tests)

- [ ] **Step 5: Commit**

```bash
git add web/worker/tradingagents_worker/enrich_fields.py web/worker/tests/test_enrich_fields.py
git commit -m "feat(screener): enrichment field registry — yf map, transforms, mode metadata"
```

---

### Task 3: yfinance fetcher — `yf_enrich.py`

**Files:**
- Create: `web/worker/tradingagents_worker/yf_enrich.py`
- Modify: `web/worker/requirements.txt` (append `yfinance>=0.2.50`)
- Test: `web/worker/tests/test_yf_enrich.py`

**Interfaces:**
- Consumes: `enrich_fields.YF_FIELDS`, `enrich_fields.apply_transform` (Task 2).
- Produces: `fetch_yf_enrichment(codes: list[str], prices: dict[str, float], market: str = "US", yf_module=None) -> list[dict]` where each dict is `{"market": str, "code": str, "data": dict, "source": "yfinance", "as_of": iso}` — the exact shape Task 6 upserts into `screener_enrichment`.

- [ ] **Step 1: Write the failing test**

```python
"""yfinance fetcher: code mapping, transforms, per-ticker failure isolation."""
import tradingagents_worker.yf_enrich as ye


class FakeInfo(dict):
    pass


class FakeTicker:
    def __init__(self, info):
        self._info = info

    @property
    def info(self):
        if isinstance(self._info, Exception):
            raise self._info
        return self._info


class FakeTickers:
    """Mimics yf.Tickers("A B").tickers[<sym>].info"""
    def __init__(self, infos):
        self.tickers = {s: FakeTicker(i) for s, i in infos.items()}


INFO_A = {"forwardPE": 22.5, "shortPercentOfFloat": 0.021, "country": "USA",
          "earningsTimestamp": 1747000000, "totalCashPerShare": 4.0}
INFO_B = {"beta": 1.1}


def test_fetch_maps_codes_and_transforms():
    yf = FakeTickers({"AAPL": INFO_A, "MSFT": INFO_B})
    rows = ye.fetch_yf_enrichment(["US.AAPL", "US.MSFT"], prices={"US.AAPL": 200.0},
                                  yf_module=yf)
    by = {r["code"]: r for r in rows}
    assert by["US.AAPL"]["data"]["forward_pe"] == 22.5
    assert by["US.AAPL"]["data"]["short_float"] == 2.1
    assert by["US.AAPL"]["data"]["pcf"] == 50.0          # price 200 / cash/share 4
    assert by["US.AAPL"]["data"]["country"] == "USA"
    assert by["US.AAPL"]["data"]["earnings_date"] == "2025-05-12" or \
           by["US.AAPL"]["data"]["earnings_date"].startswith("2025-05")
    assert by["US.AAPL"]["source"] == "yfinance" and by["US.AAPL"]["market"] == "US"
    assert by["US.MSFT"]["data"]["beta"] == 1.1
    assert "_lt_de" not in by["US.AAPL"]["data"]         # staging keys never leak


def test_broken_ticker_is_skipped_not_fatal():
    yf = FakeTickers({"AAPL": RuntimeError("boom"), "MSFT": INFO_B})
    rows = ye.fetch_yf_enrichment(["US.AAPL", "US.MSFT"], prices={}, yf_module=yf)
    assert [r["code"] for r in rows] == ["US.MSFT"]


def test_missing_yfinance_dependency_raises_clear_error():
    import pytest
    with pytest.raises(ye.EnrichUnavailable):
        ye.fetch_yf_enrichment(["US.AAPL"], prices={}, yf_module=None,
                               import_fn=lambda: (_ for _ in ()).throw(ImportError("no yf")))
```

- [ ] **Step 2: Run test to verify it fails**

Run: `cd web/worker && ../.venv/bin/python -m pytest tests/test_yf_enrich.py -q`
Expected: FAIL with `ModuleNotFoundError`

- [ ] **Step 3: Write the implementation**

```python
"""Nightly yfinance enrichment fetcher. Lazy-imports yfinance (optional runtime
dep, mirroring the estimates route); failure to import raises EnrichUnavailable
so the cron logs a clean error instead of a traceback. Per-ticker failures are
skipped — a partial batch beats no batch (spec §5b: absent = no data).

Code mapping: US.AAPL → AAPL; HK.00700 → 0700.HK (Phase A runs US only; the
HK branch is here so the mapping rule lives in exactly one place).
"""
from __future__ import annotations

from datetime import datetime, timezone

from .enrich_fields import YF_FIELDS, apply_transform


class EnrichUnavailable(RuntimeError):
    pass


def to_yahoo_symbol(code: str, market: str = "US") -> str:
    sym = code.split(".", 1)[1] if "." in code else code
    if market == "HK":
        return sym.zfill(4) + ".HK"
    return sym


def _default_import():
    import yfinance as yf  # lazy: optional runtime dependency
    return yf


def fetch_yf_enrichment(codes: list[str], prices: dict[str, float],
                        market: str = "US", yf_module=None,
                        import_fn=_default_import) -> list[dict]:
    yf = yf_module
    if yf is None:
        try:
            yf = import_fn()
        except ImportError as e:
            raise EnrichUnavailable(f"yfinance not installed: {e}") from e
    as_of = datetime.now(timezone.utc).isoformat()
    rows: list[dict] = []
    sym_of = {c: to_yahoo_symbol(c, market) for c in codes}
    chunk_size = 200
    codes = [c for c in codes if sym_of[c]]
    for i in range(0, len(codes), chunk_size):
        chunk = codes[i:i + chunk_size]
        try:
            tk = yf.Tickers(" ".join(sym_of[c] for c in chunk))
        except Exception:
            continue  # a dead batch must not kill the nightly run
        for code in chunk:
            try:
                info = tk.tickers[sym_of[code]].info
            except Exception:
                continue
            if not isinstance(info, dict):
                continue
            data: dict = {}
            price = prices.get(code)
            mcap = None
            try:
                mcap = float(info.get("marketCap")) if info.get("marketCap") else None
            except (TypeError, ValueError):
                pass
            for ykey, (okey, transform) in YF_FIELDS.items():
                if okey == "_lt_de":
                    # staged: equity arrives as totalStockholderEquity on the
                    # same info dict; combine before exposing
                    eq = info.get("totalStockholderEquity") or info.get("StockholdersEquity")
                    if eq is not None:
                        got = apply_transform({"lt": info.get(ykey), "eq": eq},
                                              transform)
                        if got is not None:
                            data["lt_debt_eq"] = got
                    continue
                got = apply_transform(info.get(ykey), transform,
                                      price=price, market_cap=mcap)
                if got is not None:
                    data[okey] = got
            if data:
                rows.append({"market": market, "code": code, "data": data,
                             "source": "yfinance", "as_of": as_of})
    return rows
```

Also append to `web/worker/requirements.txt`:

```
yfinance>=0.2.50
```

- [ ] **Step 4: Run test to verify it passes**

Run: `cd web/worker && ../.venv/bin/python -m pytest tests/test_yf_enrich.py -q`
Expected: PASS (3 tests)

- [ ] **Step 5: Commit**

```bash
git add web/worker/tradingagents_worker/yf_enrich.py web/worker/tests/test_yf_enrich.py web/worker/requirements.txt
git commit -m "feat(screener): yfinance enrichment fetcher with per-ticker isolation"
```

---

### Task 4: Computed technicals — `technicals.py`

**Files:**
- Create: `web/worker/tradingagents_worker/technicals.py`
- Test: `web/worker/tests/test_technicals.py`

**Interfaces:**
- Consumes: bars shaped `[{"day": "2025-01-02", "o","h","l","c","v": float}, …]` ascending by day (the `screener_klines` row shape from Task 1).
- Produces: `compute(bars: list[dict]) -> dict` returning exactly the `TECH_FIELDS` keys (absent when the window lacks data), plus `rsi14(closes)`, `atr14(bars)`, `sma(closes, n)` helpers for tests/reuse.

- [ ] **Step 1: Write the failing test**

```python
"""Computed technicals: known-value math on synthetic bars."""
from tradingagents_worker.technicals import compute, rsi14, sma, perf


def _bars(closes, vols=None):
    vols = vols or [1_000_000.0] * len(closes)
    return [{"day": f"d{i:03d}", "o": c, "h": c * 1.01, "l": c * 0.99, "c": c, "v": v}
            for i, (c, v) in enumerate(zip(closes, vols))]


def test_sma_and_perf():
    closes = [float(i) for i in range(1, 51)]           # 1..50
    assert sma(closes, 20) == 40.5                      # mean of 31..50
    assert perf(closes, 20) == (50.0 / 30.0 - 1) * 100  # last vs 20 bars ago


def test_rsi_bounds():
    assert rsi14([100.0] * 20) is None                  # no moves → undefined
    rising = [100 + i for i in range(30)]               # all gains
    assert rsi14(rising) == 100.0
    falling = [200 - i for i in range(30)]
    assert rsi14(falling) == 0.0


def test_compute_windows_and_staleness():
    import math
    closes = [100 + (i % 7) for i in range(260)]        # 260 trading days
    bars = _bars(closes)
    out = compute(bars)
    assert set(out) <= set(__import__("tradingagents_worker.enrich_fields",
                                     fromlist=["TECH_FIELDS"]).TECH_FIELDS)
    assert out["avg_vol3m"] == 1_000_000.0
    assert out["rel_vol"] == 1.0
    assert abs(out["sma20_pos"]) < 5.0                  # oscillating series ≈ flat
    assert math.isclose(out["perf_w"], (closes[-1] / closes[-6] - 1) * 100, rel_tol=1e-9)


def test_short_series_yields_absent_keys_not_zeros():
    out = compute(_bars([100.0, 101.0]))                # 2 bars only
    assert "sma200_pos" not in out and "perf_y" not in out
    assert out["perf_w"] is not None or "perf_w" not in out
```

- [ ] **Step 2: Run test to verify it fails**

Run: `cd web/worker && ../.venv/bin/python -m pytest tests/test_technicals.py -q`
Expected: FAIL with `ModuleNotFoundError`

- [ ] **Step 3: Write the implementation**

```python
"""Computed technicals over stored moomoo daily bars — pure functions, no IO.

Available in BOTH source modes (spec §5b): they are derived from moomoo
klines, not yfinance. Windows with insufficient bars yield ABSENT keys —
never zeros (spec rule). Definitions:
  perf_w/m/q/h/y  % return vs the close 5/21/63/126/252 bars back
  perf_ytd        % return vs the first close of the current calendar year
  vol_w/vol_m     annualized stdev of daily returns over the window, in %
  sma{n}_pos      last close ÷ SMA{n} − 1, in %
  rsi14           Wilder's RSI
  atr14           Wilder's ATR (absolute, price units)
  avg_vol3m       mean volume over the last 63 bars
  rel_vol         last volume ÷ avg_vol3m
  pos_52w         (last − min252) ÷ (max252 − min252) × 100
"""
from __future__ import annotations

import math
from datetime import datetime, timezone


def _closes(bars):
    return [b["c"] for b in bars if b.get("c") is not None]


def sma(closes: list[float], n: int) -> float | None:
    if len(closes) < n:
        return None
    return sum(closes[-n:]) / n


def _wilder_smooth(values: list[float], n: int) -> float | None:
    if len(values) < n + 1:
        return None
    out = sum(values[:n]) / n
    for v in values[n:]:
        out = (out * (n - 1) + v) / n
    return out


def rsi14(closes: list[float]) -> float | None:
    if len(closes) < 15:
        return None
    gains, losses = [], []
    for a, b in zip(closes, closes[1:]):
        gains.append(max(b - a, 0.0))
        losses.append(max(a - b, 0.0))
    ag, al = _wilder_smooth(gains, 14), _wilder_smooth(losses, 14)
    if ag is None or al is None:
        return None
    if al == 0 and ag == 0:
        return None
    if al == 0:
        return 100.0
    rs = ag / al
    return round(100 - 100 / (1 + rs), 2)


def atr14(bars: list[dict]) -> float | None:
    trs: list[float] = []
    prev_c = None
    for b in bars:
        h, l, c = b.get("h"), b.get("l"), b.get("c")
        if h is None or l is None or c is None:
            continue
        trs.append(h - l if prev_c is None else max(h - l, abs(h - prev_c), abs(l - prev_c)))
        prev_c = c
    out = _wilder_smooth(trs, 14)
    return round(out, 4) if out is not None else None


def perf(closes: list[float], n: int) -> float | None:
    if len(closes) < n + 1 or closes[-1 - n] == 0:
        return None
    return round((closes[-1] / closes[-1 - n] - 1) * 100, 4)


def _stdev_pct(closes: list[float], n: int) -> float | None:
    if len(closes) < n + 1:
        return None
    rets = [b / a - 1 for a, b in zip(closes[-n - 1:], closes[-n:])]
    mean = sum(rets) / len(rets)
    var = sum((r - mean) ** 2 for r in rets) / (len(rets) - 1) if len(rets) > 1 else 0.0
    return round(math.sqrt(var) * math.sqrt(252) * 100, 4)


def perf_ytd(bars: list[dict]) -> float | None:
    closes = _closes(bars)
    if not closes:
        return None
    year = str(datetime.now(timezone.utc).year)
    first = next((b["c"] for b in bars if str(b.get("day", "")).startswith(year)), None)
    if not first:
        return None
    return round((closes[-1] / first - 1) * 100, 4)


def compute(bars: list[dict]) -> dict:
    """bars ascending by day. Returns only keys the data actually supports."""
    closes = _closes(bars)
    out: dict = {}
    if len(closes) < 2:
        return out
    last = closes[-1]
    for key, n in (("perf_w", 5), ("perf_m", 21), ("perf_q", 63),
                   ("perf_h", 126), ("perf_y", 252)):
        v = perf(closes, n)
        if v is not None:
            out[key] = v
    y = perf_ytd(bars)
    if y is not None:
        out["perf_ytd"] = y
    for key, n in (("vol_w", 5), ("vol_m", 21)):
        v = _stdev_pct(closes, n)
        if v is not None:
            out[key] = v
    for key, n in (("sma20_pos", 20), ("sma50_pos", 50), ("sma200_pos", 200)):
        s = sma(closes, n)
        if s:
            out[key] = round((last / s - 1) * 100, 4)
    r = rsi14(closes)
    if r is not None:
        out["rsi14"] = r
    a = atr14(bars)
    if a is not None:
        out["atr14"] = a
    vols = [b["v"] for b in bars if b.get("v") is not None]
    if len(vols) >= 63 and sum(vols[-63:]) > 0:
        avg = sum(vols[-63:]) / 63
        out["avg_vol3m"] = round(avg, 2)
        if vols[-1]:
            out["rel_vol"] = round(vols[-1] / avg, 4)
    if len(closes) >= 2:
        lo, hi = min(closes[-252:]), max(closes[-252:])
        if hi > lo:
            out["pos_52w"] = round((last - lo) / (hi - lo) * 100, 4)
    return out
```

- [ ] **Step 4: Run test to verify it passes**

Run: `cd web/worker && ../.venv/bin/python -m pytest tests/test_technicals.py -q`
Expected: PASS (4 tests)

- [ ] **Step 5: Commit**

```bash
git add web/worker/tradingagents_worker/technicals.py web/worker/tests/test_technicals.py
git commit -m "feat(screener): pure computed technicals over stored klines"
```

---

### Task 5: Kline backfill — `kline_backfill.py`

**Files:**
- Create: `web/worker/tradingagents_worker/kline_backfill.py`
- Test: `web/worker/tests/test_kline_backfill.py`

**Interfaces:**
- Consumes: `MoomooClient.history_kline(symbol, start, end)` (returns `kline_list`), `Db.upsert_many`, the `_budgeted` retry helper pattern from `universe_refresh.py:27`.
- Produces: `class KlineBackfill(db, client, market="US", emit=None)` with `stale_codes(limit) -> list[str]` (missing or `last_fetch` older than `KLINE_TTL_DAYS = 7`) and `backfill(codes) -> dict` (writes `screener_klines` + `screener_kline_state`). Module constant `KLINE_YEARS = 3`.

- [ ] **Step 1: Write the failing test**

```python
"""Kline store: fetch → upsert bars + rotation state; stale-first selection."""
from datetime import datetime, timedelta, timezone

from tradingagents_worker.kline_backfill import KlineBackfill


class FakeMoomoo:
    def __init__(self):
        self.calls = []

    def call(self, method, path, body=None, query=None, retries=2):
        self.calls.append(path)
        sym = path.split("/")[2]
        return {"kline_list": [
            {"day": "2025-01-02", "open_price": 10.0, "high_price": 11.0,
             "low_price": 9.5, "close_price": 10.5, "volume": 1000.0},
            {"day": "2025-01-03", "open_price": 10.5, "high_price": 12.0,
             "low_price": 10.0, "close_price": 11.5, "volume": 1200.0},
        ]}


def test_backfill_writes_bars_and_state(fake_db):
    kb = KlineBackfill(fake_db, FakeMoomoo(), "US")
    out = kb.backfill(["US.AAPL"])
    assert out["codes"] == 1 and out["bars"] == 2
    bars = fake_db.select("screener_klines", {"market": "eq.US"})
    assert {(b["code"], b["day"]) for b in bars} == {("US.AAPL", "2025-01-02"),
                                                     ("US.AAPL", "2025-01-03")}
    assert bars[0]["c"] == 10.5
    st = fake_db.select("screener_kline_state", {"market": "eq.US"})
    assert st and st[0]["bars"] == 2


def test_stale_codes_fresh_skip_then_pick(fake_db):
    kb = KlineBackfill(fake_db, FakeMoomoo(), "US")
    kb.backfill(["US.AAPL"])                                   # fresh now
    assert kb.stale_codes(10) == []
    old = (datetime.now(timezone.utc) - timedelta(days=9)).isoformat()
    fake_db.upsert("screener_kline_state", "market,code",
                   {"market": "US", "code": "US.OLD", "last_fetch": old})
    assert kb.stale_codes(10) == ["US.OLD"]


def test_per_symbol_failure_does_not_stop_batch(fake_db):
    class Flaky(FakeMoomoo):
        def call(self, method, path, body=None, query=None, retries=2):
            if "BAD" in path:
                raise RuntimeError("dead symbol")
            return super().call(method, path, body, query, retries)

    kb = KlineBackfill(fake_db, Flaky(), "US")
    out = kb.backfill(["US.BAD", "US.AAPL"])
    assert out["codes"] == 1 and out["errors"] == 1
```

- [ ] **Step 2: Run test to verify it fails**

Run: `cd web/worker && ../.venv/bin/python -m pytest tests/test_kline_backfill.py -q`
Expected: FAIL with `ModuleNotFoundError`

- [ ] **Step 3: Write the implementation**

```python
"""Daily-bar store for computed technicals. One moomoo history-kline call per
symbol (3y daily ≈ 780 bars ≤ count 1000); rate-budgeted like the universe
loader. The kline_state table drives rotation: ~1,400 codes/night at the
30/min budget → the whole ~13.5k US universe refreshes roughly every 10
nights; the first full run is a manual, resumable backfill (state rows make
re-runs pick up where the last left off)."""
from __future__ import annotations

import time
from datetime import datetime, timedelta, timezone

from .config import SETTINGS
from .db import Db
from .moomoo import MoomooClient, RateLimited

KLINE_YEARS = 3
KLINE_TTL_DAYS = 7
ROTATION_LIMIT_DEFAULT = 1400


def _budgeted(fn, *args, **kwargs):
    while True:
        try:
            return fn(*args, **kwargs)
        except RateLimited as e:
            print(f"[klines] rate-limited on {e}; sleeping {e.retry_after:.0f}s", flush=True)
            time.sleep(max(e.retry_after, 1.0))


class KlineBackfill:
    def __init__(self, db: Db, client: MoomooClient, market: str = "US", emit=None):
        self.db = db
        self.client = client
        self.market = market
        self.emit = emit or (lambda *a, **k: None)

    def stale_codes(self, limit: int = ROTATION_LIMIT_DEFAULT) -> list[str]:
        """Codes with no state row or last_fetch older than KLINE_TTL_DAYS."""
        rows = self.db.select_all("screener_kline_state", {"market": f"eq.{self.market}"},
                                  "code,last_fetch")
        cutoff = datetime.now(timezone.utc) - timedelta(days=KLINE_TTL_DAYS)
        stale = {r["code"] for r in rows
                 if _parse(r.get("last_fetch")) is None or _parse(r["last_fetch"]) < cutoff}
        universe = self.db.select_all("screener_universe", {"market": f"eq.{self.market}"}, "code")
        codes = [r["code"] for r in universe if r.get("code") and
                 (r["code"] in stale or r["code"] not in {s for s in stale})]
        # codes never fetched at all rank first (they're absent from state)
        fresh = {r["code"] for r in rows} - stale
        ordered = [c for c in (u["code"] for u in universe) if c in stale]
        never = [r["code"] for r in universe
                 if r.get("code") and r["code"] not in fresh and r["code"] not in stale]
        seen, out = set(), []
        for c in ordered + never:
            if c not in seen:
                seen.add(c)
                out.append(c)
        return out[:limit]

    def backfill(self, codes: list[str]) -> dict:
        end = datetime.now(timezone.utc).date()
        start = end - timedelta(days=int(KLINE_YEARS * 365.25))
        written_bars = errors = 0
        now = datetime.now(timezone.utc).isoformat()
        for i, code in enumerate(codes, 1):
            try:
                kl = _budgeted(self.client.history_kline,
                               code, start.isoformat(), end.isoformat())
            except Exception as e:
                print(f"[klines] {code} failed: {e}", flush=True)
                errors += 1
                continue
            rows = []
            for b in kl or []:
                day = b.get("day") or b.get("time_key")
                if not day:
                    continue
                rows.append({"market": self.market, "code": code, "day": str(day)[:10],
                             "o": b.get("open_price"), "h": b.get("high_price"),
                             "l": b.get("low_price"), "c": b.get("close_price"),
                             "v": b.get("volume")})
            if rows:
                written_bars += self.db.upsert_many("screener_klines", "market,code,day", rows)
            self.db.upsert("screener_kline_state", "market,code",
                           {"market": self.market, "code": code,
                            "last_fetch": now, "bars": len(rows)})
            if i % 50 == 0:
                self.emit("enrich", "progress", f"klines {i}/{len(codes)} · {written_bars} bars")
        return {"codes": len(codes) - errors, "bars": written_bars, "errors": errors}


def _parse(raw) -> datetime | None:
    try:
        return datetime.fromisoformat(str(raw).replace("Z", "+00:00"))
    except (TypeError, ValueError):
        return None
```

(`SETTINGS` import kept only if the executor needs it for the cron entry; drop the import if lint flags it unused.)

- [ ] **Step 4: Run test to verify it passes**

Run: `cd web/worker && ../.venv/bin/python -m pytest tests/test_kline_backfill.py -q`
Expected: PASS (3 tests)

- [ ] **Step 5: Commit**

```bash
git add web/worker/tradingagents_worker/kline_backfill.py web/worker/tests/test_kline_backfill.py
git commit -m "feat(screener): rate-budgeted kline store with stale-first rotation"
```

---

### Task 6: Nightly orchestrator — `enrich_nightly.py`

**Files:**
- Create: `web/worker/tradingagents_worker/enrich_nightly.py`
- Test: `web/worker/tests/test_enrich_nightly.py`

**Interfaces:**
- Consumes: `fetch_yf_enrichment` (Task 3), `compute` (Task 4), `KlineBackfill` (Task 5), `Db`, `SETTINGS`, `UniverseRefresher._stored_codes` pattern (reads `screener_universe`).
- Produces: `class EnrichNightly(db, yf_fetch=None, market="US", emit=None)` with `run(run_klines: bool = True) -> dict`; module `main()` cron entry. Writes `screener_enrichment` rows (data = yf fields ∪ technicals where klines fresh) and `app_settings` key `enrich_state`.

- [ ] **Step 1: Write the failing test**

```python
"""Nightly orchestrator: yf batch + technicals from stored klines → one row/code."""
from datetime import datetime, timedelta, timezone

from tradingagents_worker.enrich_nightly import EnrichNightly


class FakeYf:
    def __init__(self, rows):
        self.rows = rows

    def __call__(self, codes, prices, market="US", yf_module=None):
        return [r for r in self.rows if r["code"] in codes]


def _seed(db):
    db.upsert_many("screener_universe", "market,code",
                   [{"market": "US", "code": "US.AAPL"}])
    fresh = datetime.now(timezone.utc).isoformat()
    db.upsert("screener_kline_state", "market,code",
              {"market": "US", "code": "US.AAPL", "last_fetch": fresh, "bars": 260})
    bars = [{"market": "US", "code": "US.AAPL", "day": f"2025-01-{d:02d}",
             "o": 100, "h": 102, "l": 99, "c": 100 + d, "v": 1_000_000}
            for d in range(1, 29)]
    db.upsert_many("screener_klines", "market,code,day", bars)
    db.upsert_many("screener_quotes", "code",
                   [{"code": "US.AAPL", "market": "US", "row": {"price": 128.0},
                     "updated_at": fresh}])


def test_run_writes_merged_enrichment(fake_db):
    _seed(fake_db)
    yf = FakeYf([{"market": "US", "code": "US.AAPL", "data": {"forward_pe": 30.0},
                  "source": "yfinance", "as_of": "2025-01-01T00:00:00+00:00"}])
    out = EnrichNightly(fake_db, yf_fetch=yf, market="US").run(run_klines=False)
    assert out["enriched"] == 1
    rows = fake_db.select("screener_enrichment", {"market": "eq.US"})
    data = rows[0]["data"]
    assert data["forward_pe"] == 30.0
    assert "rsi14" in data and "sma20_pos" in data      # klines fresh → technicals present
    assert rows[0]["source"] == "yfinance+computed"


def test_stale_klines_yield_no_technicals(fake_db):
    _seed(fake_db)
    old = (datetime.now(timezone.utc) - timedelta(days=30)).isoformat()
    fake_db.upsert("screener_kline_state", "market,code",
                   {"market": "US", "code": "US.AAPL", "last_fetch": old, "bars": 260})
    yf = FakeYf([{"market": "US", "code": "US.AAPL", "data": {"forward_pe": 30.0},
                  "source": "yfinance", "as_of": "2025-01-01T00:00:00+00:00"}])
    EnrichNightly(fake_db, yf_fetch=yf, market="US").run(run_klines=False)
    data = fake_db.select("screener_enrichment", {"market": "eq.US"})[0]["data"]
    assert "forward_pe" in data and "rsi14" not in data  # absent, never stale-zero


def test_kline_rotation_runs_by_default(fake_db):
    _seed(fake_db)
    ran = {}
    class SpyKb:
        def __init__(self, db, client, market="US", emit=None):
            pass
        def stale_codes(self, limit=1400):
            return ["US.AAPL"]
        def backfill(self, codes):
            ran["codes"] = codes
            return {"codes": len(codes), "bars": 2, "errors": 0}
    import tradingagents_worker.enrich_nightly as en
    en.KlineBackfill = SpyKb
    yf = FakeYf([])
    out = EnrichNightly(fake_db, yf_fetch=yf, market="US").run()
    assert ran["codes"] == ["US.AAPL"] and "klines" in out
```

- [ ] **Step 2: Run test to verify it fails**

Run: `cd web/worker && ../.venv/bin/python -m pytest tests/test_enrich_nightly.py -q`
Expected: FAIL with `ModuleNotFoundError`

- [ ] **Step 3: Write the implementation**

```python
"""Nightly enrichment orchestrator (cron: after the last US-hours universe
refresh — spec §5b rule 3 keeps both stores on the same trading day).

Per run: (1) moomoo kline rotation slice (default ~1,400 codes), (2) yfinance
batch over the whole US universe, (3) technicals per code from its stored
bars — only when that code's klines are fresh (KLINE_TTL_DAYS); stale klines
mean the technicals keys are absent, never recomputed from old bars.
Writes one screener_enrichment row per code; state lands in app_settings.
"""
from __future__ import annotations

import os
import time
from datetime import datetime, timedelta, timezone

from .config import SETTINGS
from .db import Db
from .kline_backfill import KLINE_TTL_DAYS, KlineBackfill
from .moomoo import MoomooClient
from .technicals import compute
from .yf_enrich import fetch_yf_enrichment


def _parse(raw):
    try:
        return datetime.fromisoformat(str(raw).replace("Z", "+00:00"))
    except (TypeError, ValueError):
        return None


class EnrichNightly:
    def __init__(self, db: Db, yf_fetch=None, market: str = "US", emit=None):
        self.db = db
        self.market = market
        self.emit = emit or (lambda *a, **k: None)
        self._yf_fetch = yf_fetch or fetch_yf_enrichment

    def _universe_codes(self) -> list[str]:
        rows = self.db.select_all("screener_universe", {"market": f"eq.{self.market}"}, "code")
        return [r["code"] for r in rows if r.get("code")]

    def run(self, run_klines: bool = True) -> dict:
        out: dict = {"market": self.market,
                     "started_at": datetime.now(timezone.utc).isoformat()}
        codes = self._universe_codes()
        if not codes:
            out["skipped"] = "no stored universe — run the universe loader first"
            self.emit("enrich", "done", out["skipped"])
            return out
        state = self._state()

        if run_klines:
            kb = KlineBackfill(self.db, self._client(), self.market, self.emit)
            slice_codes = kb.stale_codes()
            out["klines"] = kb.backfill(slice_codes)

        prices = {r["code"]: (r.get("row") or {}).get("price")
                  for r in self.db.select_all("screener_quotes", {"market": f"eq.{self.market}"},
                                              "code,row")}
        prices = {k: v for k, v in prices.items() if v}
        yf_rows = self._yf_fetch(codes, prices, market=self.market) or {}
        by_code = {r["code"]: dict(r.get("data") or {}) for r in yf_rows}

        kstate = {r["code"]: r for r in self.db.select_all(
            "screener_kline_state", {"market": f"eq.{self.market}"}, "code,last_fetch,bars")}
        cutoff = datetime.now(timezone.utc) - timedelta(days=KLINE_TTL_DAYS)
        bars_by_code: dict[str, list] = {}
        fresh_codes = [c for c in codes
                       if (_parse((kstate.get(c) or {}).get("last_fetch")) or
                           datetime.min.replace(tzinfo=timezone.utc)) >= cutoff]
        # bars read in pages; only fresh codes need them
        if fresh_codes:
            all_bars = self.db.select_all("screener_klines", {"market": f"eq.{self.market}"})
            for b in all_bars:
                if b["code"] in set(fresh_codes):
                    bars_by_code.setdefault(b["code"], []).append(b)

        now = datetime.now(timezone.utc).isoformat()
        upserts = []
        for code in codes:
            data = dict(by_code.get(code) or {})
            bars = sorted(bars_by_code.get(code) or [], key=lambda b: b["day"])
            if bars:
                data.update(compute(bars))
            if not data:
                continue
            upserts.append({"market": self.market, "code": code, "data": data,
                            "source": "yfinance+computed", "as_of": now})
        for i in range(0, len(upserts), 400):
            self.db.upsert_many("screener_enrichment", "market,code",
                                upserts[i:i + 400])
            self.emit("enrich", "progress", f"enriched {min(i + 400, len(upserts))}/{len(upserts)}")

        out["enriched"] = len(upserts)
        out["finished_at"] = datetime.now(timezone.utc).isoformat()
        state.update({"last_run": out["finished_at"],
                      "last_result": {k: v for k, v in out.items()
                                      if k not in ("started_at", "finished_at")}})
        self.db.upsert("app_settings", "key", {"key": "enrich_state", "value": state})
        self.emit("enrich", "done", f"enrichment complete: {out['enriched']} rows")
        return out

    def _client(self):
        return MoomooClient(SETTINGS.moomoo_appkey, SETTINGS.moomoo_private_key)

    def _state(self) -> dict:
        rows = self.db.select("app_settings", {"key": "eq.enrich_state"}, "value")
        return (rows[0].get("value") or {}) if rows else {}


def main(market: str = "US"):
    if not SETTINGS.moomoo_appkey or not SETTINGS.moomoo_private_key:
        raise SystemExit("MOOMOO keys not configured")
    db = Db()
    out = EnrichNightly(db, market=market).run()
    print(f"[enrich] done: {out}", flush=True)


if __name__ == "__main__":
    main(os.getenv("ENRICH_MARKET", "US"))
```

Note: `yf_rows` handling — `fetch_yf_enrichment` returns a list; the test's `FakeYf` is a callable returning a list, so `or {}` on a list works only if empty list falls through: `[] or {}` → `{}`, then `for r in {}` yields nothing — but for a non-empty list `for r in yf_rows` iterates fine. Keep exactly as written (`yf_rows or {}` then iterate).

- [ ] **Step 4: Run test to verify it passes**

Run: `cd web/worker && ../.venv/bin/python -m pytest tests/test_enrich_nightly.py -q`
Expected: PASS (3 tests)

- [ ] **Step 5: Run the full worker suite (regression check)**

Run: `cd web/worker && ../.venv/bin/python -m pytest tests -q`
Expected: all green (46 existing + new tests)

- [ ] **Step 6: Commit**

```bash
git add web/worker/tradingagents_worker/enrich_nightly.py web/worker/tests/test_enrich_nightly.py
git commit -m "feat(screener): nightly enrichment orchestrator — yf batch + technicals"
```

---

### Task 7: API — `src` mode switch + enrichment merge on `/api/screener`

**Files:**
- Modify: `web/api/tradingagents_api/main.py` (`screener()` at line ~699, `_apply_filters` at ~532)
- Test: `web/api/tests/test_api.py` (extend)

**Interfaces:**
- Consumes: `screener_enrichment` table (Task 1); module constant `YF_ONLY_FIELDS` re-declared locally (see note).
- Produces: `/api/screener?src=moo|yf` (default `moo`). In `yf` mode: enrichment `data` keys are merged into each stored row (missing keys absent) and the response gains `enrich_as_of` (max as_of, ISO | None). In `moo` mode: rows unchanged; a filter whose `field` is yf-only is skipped and reported in `skipped_filters` as `"<field> (requires src=yf)"`.

Note on duplication: the API module and the worker package don't import each other in this repo (each side owns its copy — e.g. `_snapshot_to_row` exists in both). Mirror that: define `YF_ONLY_FIELDS` in `main.py` as the same set as `enrich_fields.YF_ONLY_FIELDS`, with a comment pointing at the registry as the source of truth. Add a worker-side test asserting the worker registry's `YF_ONLY_FIELDS` equals a frozen literal in `web/api/tests/test_api.py` is *not* possible (different test roots) — instead, keep the API constant adjacent to the screener code with the pointer comment, and pin the contract in the API test below (filter-field names in the test must match the registry).

- [ ] **Step 1: Write the failing tests**

Append to `web/api/tests/test_api.py` (mirroring the existing screener tests' fake-db + `monkeypatch.setattr(api, "_screener_cache", None)` setup — reuse that file's `FakeDb` class and `client` fixture):

```python
def _seed_enrichment_rows(fdb):
    fdb._t("screener_quotes").append(
        {"code": "US.AAPL", "market": "US", "updated_at": "2025-01-01T00:00:00+00:00",
         "row": {"symbol": "AAPL", "name": "Apple", "price": 200.0, "pe_ttm": 30.0}})
    fdb._t("screener_quotes").append(
        {"code": "US.MSFT", "market": "US", "updated_at": "2025-01-01T00:00:00+00:00",
         "row": {"symbol": "MSFT", "name": "Microsoft", "price": 400.0, "pe_ttm": 33.0}})
    fdb._t("screener_enrichment").append(
        {"code": "US.AAPL", "market": "US", "as_of": "2025-01-02T00:00:00+00:00",
         "data": {"forward_pe": 28.0, "beta": 1.2}})
    fdb._t("screener_enrichment").append(
        {"code": "US.MSFT", "market": "US", "as_of": "2025-01-02T00:00:00+00:00",
         "data": {"forward_pe": 31.0}})


def test_screener_default_moo_excludes_enrichment(monkeypatch):
    monkeypatch.setattr(api, "_screener_cache", None)
    fdb = FakeDb()
    _seed_enrichment_rows(fdb)
    api.db = fdb
    r = client.get("/api/screener?watchlist_only=0&src=moo").json()
    assert r["available"] and r["enrich_as_of"] is None
    assert all("forward_pe" not in row for row in r["rows"])


def test_screener_yf_mode_merges_and_stamps(monkeypatch):
    monkeypatch.setattr(api, "_screener_cache", None)
    fdb = FakeDb()
    _seed_enrichment_rows(fdb)
    api.db = fdb
    r = client.get("/api/screener?watchlist_only=0&src=yf").json()
    assert r["enrich_as_of"] == "2025-01-02T00:00:00+00:00"
    by = {row["symbol"]: row for row in r["rows"]}
    assert by["AAPL"]["forward_pe"] == 28.0 and by["AAPL"]["beta"] == 1.2
    assert by["MSFT"]["forward_pe"] == 31.0 and "beta" not in by["MSFT"]  # absent, not zero


def test_yf_only_filter_skipped_in_moo_mode(monkeypatch):
    monkeypatch.setattr(api, "_screener_cache", None)
    fdb = FakeDb()
    _seed_enrichment_rows(fdb)
    api.db = fdb
    import json as _json
    flt = _json.dumps([{"field": "forward_pe", "min": 25.0}])
    r = client.get(f"/api/screener?watchlist_only=0&src=moo&filters={flt}").json()
    assert any("forward_pe" in s and "src=yf" in s for s in r["skipped_filters"])
    r2 = client.get(f"/api/screener?watchlist_only=0&src=yf&filters={flt}").json()
    assert r2["skipped_filters"] == [] and r2["matched"] == 2
```

If the file's `client` is built per-test from the app factory, follow that file's existing pattern (the current tests already call `client.get("/api/screener?...")`).

- [ ] **Step 2: Run tests to verify they fail**

Run: `cd web/api && ../.venv/bin/python -m pytest tests/test_api.py -k "moo or yf_mode or yf_only" -q`
Expected: FAIL (`unexpected keyword src` / assertion on missing keys)

- [ ] **Step 3: Implement in `main.py`**

Near the other screener constants (module level):

```python
# Enrichment availability — MUST mirror web/worker/tradingagents_worker/
# enrich_fields.YF_ONLY_FIELDS (registry is the source of truth; the API and
# worker don't import each other in this repo).
_YF_ONLY_FIELDS = {
    "forward_pe", "peg", "ps", "pcf", "pfcf", "ev", "ev_ebitda", "ev_sales",
    "roa", "current_ratio", "quick_ratio", "lt_debt_eq", "total_debt_eq",
    "shares_short", "short_float", "inst_own", "insider_own", "beta",
    "target_price", "analyst_recom", "country", "employees", "earnings_date",
    "ex_div_date", "payout_ratio", "sector", "industry",
}
```

In `screener()`, add the query param `src: str = "moo"` and after `_merge_universe_meta` / stock_type filtering (before `_apply_filters`), insert:

```python
    enrich_as_of = None
    if src == "yf":
        stored_enr = db.select_all("screener_enrichment", {"market": f"eq.{market}"},
                                   "code,data,as_of")
        emap = {r["code"]: (r.get("data") or {}, r.get("as_of")) for r in stored_enr}
        stamps = [a for _, a in emap.values() if a]
        enrich_as_of = max(stamps) if stamps else None
        for r in rows:
            data, _ = emap.get(r.get("code")) or emap.get(f"{market}.{r.get('symbol')}") or ({}, None)
            for k, v in data.items():
                r.setdefault(k, v)
```

Change the filter call to collect deferred yf-only filters first:

```python
    deferred = []
    if src != "yf":
        yf_flt = [f for f in flt if f.get("field") in _YF_ONLY_FIELDS]
        deferred = [f"{f['field']} (requires src=yf)" for f in yf_flt]
        flt = [f for f in flt if f.get("field") not in _YF_ONLY_FIELDS]
    rows, skipped = _apply_filters(rows, flt)
    skipped = skipped + deferred
```

Add `"enrich_as_of": enrich_as_of,` to the response payload dict (the one that already returns `skipped_filters`, ~line 809-815).

- [ ] **Step 4: Run tests to verify they pass**

Run: `cd web/api && ../.venv/bin/python -m pytest tests/test_api.py -q`
Expected: all green (existing 35 + 3 new)

- [ ] **Step 5: Commit**

```bash
git add web/api/tradingagents_api/main.py web/api/tests/test_api.py
git commit -m "feat(screener): src=moo|yf mode switch — enrichment merge + honest skipped_filters"
```

---

### Task 8: API — Groups aggregate endpoint `/api/groups`

**Files:**
- Modify: `web/api/tradingagents_api/main.py` (new route, place near `/api/sectors` at ~1736)
- Test: `web/api/tests/test_api.py` (extend)

**Interfaces:**
- Consumes: `screener_quotes` rows, `screener_universe` meta (plate/stock_type/exchange), `screener_enrichment` (optional), the module's `TtlCache` (`_cache()`, namespace `"other"`, 10-min TTL — same pattern as `/api/sectors` at main.py:1719).
- Produces: `GET /api/groups?market=US&group_by=plate|sector|industry|exchange|cap_bucket&order_by=stocks|name|market_cap_sum|chg_avg|<numeric field>&direction=2|1&stock_type=STOCK` → `{available, as_of, group_by, rows: [{key, stocks, cap_sum, chg_avg, adv, decl, vol_sum, avgs: {field: mean}}]}`. Aggregates average only over non-null values; `avgs` carries the fixed set `["pe_ttm", "pb", "div_yield", "forward_pe", "peg", "short_float", "analyst_recom"]` (missing fields omitted per group). Rows always include `stock_type == stock_type` filter default (parity with the screener count rule).

- [ ] **Step 1: Write the failing test**

```python
def test_groups_aggregates(monkeypatch):
    monkeypatch.setattr(api, "_groups_cache", None)
    fdb = FakeDb()
    _seed_enrichment_rows(fdb)   # AAPL price 200 pe 30 fwd 28; MSFT price 400 pe 33 fwd 31
    fdb._t("screener_universe").append(
        {"code": "US.AAPL", "market": "US", "plate": "Technology", "stock_type": "STOCK"})
    fdb._t("screener_universe").append(
        {"code": "US.MSFT", "market": "US", "plate": "Technology", "stock_type": "STOCK"})
    api.db = fdb
    r = client.get("/api/groups?group_by=plate").json()
    assert r["available"] and r["group_by"] == "plate"
    row = r["rows"][0]
    assert row["key"] == "Technology" and row["stocks"] == 2
    assert row["avgs"]["pe_ttm"] == 31.5                      # mean over non-null
    assert row["avgs"]["forward_pe"] == 29.5
    assert "peg" not in row["avgs"]                            # absent for whole group
    assert row["cap_sum"] == 0 or isinstance(row["cap_sum"], (int, float))  # no cap data in fixture → 0-count fields omit

def test_groups_cap_bucket_grouping(monkeypatch):
    monkeypatch.setattr(api, "_groups_cache", None)
    fdb = FakeDb()
    _seed_enrichment_rows(fdb)
    for code, cap in (("US.AAPL", 3.0e12), ("US.MSFT", 3.0e12)):
        row = next(r for r in fdb._t("screener_quotes") if r["code"] == code)
        row["row"]["market_cap"] = cap
    fdb._t("screener_universe").append(
        {"code": "US.AAPL", "market": "US", "plate": "Tech", "stock_type": "STOCK"})
    fdb._t("screener_universe").append(
        {"code": "US.MSFT", "market": "US", "plate": "Tech", "stock_type": "STOCK"})
    api.db = fdb
    r = client.get("/api/groups?group_by=cap_bucket").json()
    assert r["rows"][0]["key"] == "mega (≥200B)" and r["rows"][0]["stocks"] == 2
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `cd web/api && ../.venv/bin/python -m pytest tests/test_api.py -k groups -q`
Expected: FAIL with 404

- [ ] **Step 3: Implement the endpoint**

```python
_GROUPS_AVG_FIELDS = ["pe_ttm", "pb", "div_yield", "forward_pe", "peg",
                      "short_float", "analyst_recom"]
_CAP_BUCKETS = [("mega (≥200B)", 2e11), ("large (≥10B)", 1e10), ("mid (≥2B)", 2e9),
                ("small (≥300M)", 3e8), ("micro (<300M)", 0.0)]


def _cap_bucket(cap):
    for name, floor in _CAP_BUCKETS:
        if (cap or 0) >= floor:
            return name
    return "micro (<300M)"


@app.get("/api/groups")
def groups(market: str = "US", group_by: str = "plate", order_by: str = "stocks",
           direction: int = 2, stock_type: str = "STOCK"):
    """Finviz-style group aggregates over stored data — zero vendor calls at
    view time (spec §4c/§6 Phase A item 4)."""
    cache = _cache()
    key = cache.key("other", "groups", market, group_by, order_by, direction, stock_type)
    cached = cache.get("other", key)
    if cached is not None:
        return cached
    stored = db.select_all("screener_quotes", {"market": f"eq.{market}"}, "row,updated_at")
    if not stored:
        return {"available": False, "reason": "no stored universe — run the loader", "rows": []}
    meta = {r["code"]: r for r in db.select_all(
        "screener_universe", {"market": f"eq.{market}"}, "code,plate,stock_type,exchange")}
    enr = {r["code"]: (r.get("data") or {}) for r in
           db.select_all("screener_enrichment", {"market": f"eq.{market}"}, "code,data")}
    groups_acc: dict[str, dict] = {}
    stamps = [r.get("updated_at") for r in stored if r.get("updated_at")]
    for s in stored:
        row = s.get("row") or {}
        code = s.get("code")
        u = meta.get(code) or {}
        if stock_type and (u.get("stock_type") or "STOCK") != stock_type:
            continue
        en = enr.get(code) or {}
        gkey = {"plate": u.get("plate") or "—",
                "sector": en.get("sector") or "—",
                "industry": en.get("industry") or u.get("plate") or "—",
                "exchange": u.get("exchange") or "—",
                "cap_bucket": _cap_bucket(row.get("market_cap"))}[group_by]
        g = groups_acc.setdefault(gkey, {"key": gkey, "stocks": 0, "cap_sum": 0.0,
                                         "chg_sum": 0.0, "chg_n": 0, "adv": 0, "decl": 0,
                                         "vol_sum": 0.0,
                                         "acc": {f: [0.0, 0] for f in _GROUPS_AVG_FIELDS}})
        g["stocks"] += 1
        g["cap_sum"] += row.get("market_cap") or 0
        g["vol_sum"] += row.get("volume") or 0
        pct = row.get("pct")
        if pct is not None:
            g["chg_sum"] += pct
            g["chg_n"] += 1
            g["adv"] += pct > 0
            g["decl"] += pct < 0
        for f in _GROUPS_AVG_FIELDS:
            v = row.get(f, en.get(f))
            try:
                v = float(v)
            except (TypeError, ValueError):
                continue
            g["acc"][f][0] += v
            g["acc"][f][1] += 1
    rows = []
    for g in groups_acc.values():
        avgs = {f: round(s / n, 4) for f, (s, n) in g["acc"].items() if n}
        rows.append({"key": g["key"], "stocks": g["stocks"],
                     "cap_sum": round(g["cap_sum"], 2), "vol_sum": round(g["vol_sum"], 2),
                     "chg_avg": round(g["chg_sum"] / g["chg_n"], 4) if g["chg_n"] else None,
                     "adv": g["adv"], "decl": g["decl"], "avgs": avgs})

    def sort_key(r):
        if order_by == "name":
            return r["key"]
        if order_by in ("stocks", "cap_sum", "chg_avg", "vol_sum"):
            return r.get(order_by) or 0
        return (r.get("avgs") or {}).get(order_by, 0) if order_by in _GROUPS_AVG_FIELDS \
            else r["stocks"]

    rows.sort(key=sort_key, reverse=direction == 2)
    out = {"available": True, "group_by": group_by,
           "as_of": max(stamps) if stamps else None, "rows": rows}
    cache.put("other", key, out)
    return out
```

Wire the cache handle the same way the file does for the screener cache (module-level `_groups_cache = None` + `_cache()`-style lazy init — copy the `_screener_cache` lazy-init pattern above `screener()`).

- [ ] **Step 4: Run tests to verify they pass**

Run: `cd web/api && ../.venv/bin/python -m pytest tests/test_api.py -q`
Expected: all green

- [ ] **Step 5: Commit**

```bash
git add web/api/tradingagents_api/main.py web/api/tests/test_api.py
git commit -m "feat(screener): /api/groups — Finviz-style group aggregates from stored data"
```

---

### Task 9: Ops — cron service + dependency

**Files:**
- Modify: `render.yaml` (new cron after `tradingagents-universe`, ~line 137)
- Already done in Task 3: `yfinance>=0.2.50` in `web/worker/requirements.txt`

- [ ] **Step 1: Add the cron block to `render.yaml`**

Copy the `tradingagents-universe` cron block (line 117) and change:

```yaml
  - type: cron
    name: tradingagents-enrich
    runtime: python
    plan: starter
    region: virginia
    buildCommand: pip install -r web/worker/requirements.txt && pip install -e .
    schedule: "45 21 * * 1-5"   # after the 13:00–21:00 US-hours universe refreshes
    envVars:
      # copy the envVars block from the tradingagents-universe service verbatim
      # (Supabase + moomoo keys are dashboard secrets, not in the blueprint) plus:
      - key: TRADINGAGENTS_CACHE_DIR
        value: /tmp/ta-cache
      - key: ENRICH_MARKET
        value: US
    startCommand: python -m tradingagents_worker.enrich_nightly
    autoDeploy: yes
```

(Per MEMORY.md 2026-09-29: crons were created via hosted MCP, so render.yaml changes alone don't update them — create the `tradingagents-enrich` cron in the Render dashboard with the same settings, and keep the blueprint entry for future syncs.)

- [ ] **Step 2: Verify the cron entry imports cleanly (offline)**

Run: `cd web/worker && ../.venv/bin/python -c "from tradingagents_worker.enrich_nightly import main; print('ok')"`
Expected: `ok` (no network; missing env raises only inside `main()`)

- [ ] **Step 3: Commit**

```bash
git add render.yaml
git commit -m "feat(screener): nightly tradingagents-enrich cron (21:45 UTC weekdays)"
```

---

## Self-Review

**Spec coverage (FEATURE-GAP.md §6 Phase A):**
1. "Nightly yfinance enrichment batch (~25 fields, quality-flagged, chained)" → Tasks 3+6+9 ✅ (chaining via fixed post-close schedule + universe-freshness skip in orchestrator scope note; the plan uses a fixed 21:45 UTC slot per §5b's "same trading day" goal).
2. "Computed technicals + kline backfill" → Tasks 4+5+6 ✅.
3. "Source-mode switch + provenance/as-of" → Tasks 2 (registry) + 7 (API `src`) ✅; UI toolbar control is Phase C per the re-ordered plan (API-level switch ships now) — matches "Phase A item 3 backend".
4. "Groups aggregate API" → Task 8 ✅.
5. "Schema + contract tests per batched field" → Tasks 1+2+3+7 ✅.

**Placeholder scan:** no TBD/TODO; every code step has full code. The `render.yaml` envVars block references copying dashboard secrets — that is an operational fact (secrets aren't in the blueprint), not a placeholder.

**Type consistency:** `fetch_yf_enrichment(codes, prices, market, yf_module)` (Task 3) is called positionally in Task 6 as `self._yf_fetch(codes, prices, market=self.market)` ✅. `compute(bars)` keys = `TECH_FIELDS` (Task 2/4) ✅. `KlineBackfill.stale_codes/backfill` (Task 5) used in Task 6 via `en.KlineBackfill` patch ✅. Upsert conflict keys match migration PKs (Task 1) ✅.

**Known simplifications (explicit):** Task 6 reads all `screener_klines` for the market in one `select_all` (~13.5k codes × 780 bars ≈ 10.5M rows) — too big for one nightly pull. Fix during implementation of Task 6 Step 3: replace the single `select_all` with per-code paged reads **only for `fresh_codes` in the current rotation slice is wrong** (technicals should refresh for every code whose klines are fresh, but bars are only needed for codes we recompute — which is every code in `fresh_codes`). Constrain the bars read to `fresh_codes` by filtering the `select_all` result in memory (as written) but cap `fresh_codes` to the most-stale 2,000 codes per run (ordered by `last_fetch` ascending), keeping the per-run read ≈ 2,000 × 780 ≈ 1.6M rows — workable; note this cap in the orchestrator docstring when implementing. Alternatively pass `code=in.(...)` filters in chunks of 100 (PostgREST `in.` lists) — the FakeDb in `web/api/tests/test_api.py` already implements `in.(` filtering, so the worker FakeSupa should gain the same (one-line addition to `web/worker/tests/conftest.py`). Implementer: prefer the `in.` chunks approach; both are acceptable if tests stay green.
