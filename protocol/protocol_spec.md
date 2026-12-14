# Protocol `curve_fx_eval` specification

The evaluator is a line-delimited JSON (NDJSON) subprocess. Every frame is one
UTF-8 JSON object followed by `\n`; stdout is protocol-only and diagnostics go
to stderr. There is no fixed frame-size cap or protocol version field:
the literal `protocol` value is `curve_fx_eval` in every frame.

## Lifecycle

`serve` writes `hello`, then accepts one immutable `open_session`, an optional
`register_grid`, one or more `evaluate_batch` requests, `close_session`, and
`shutdown`. A process admits at most one session and one registered grid; a new
evaluator process is required for another session.

### `hello`

```json
{
  "protocol": "curve_fx_eval",
  "type": "hello",
  "evaluator_identity": {
    "harness_version": "1.0.0",
    "pool_version": "0.1.0",
    "policy_id": "none",
    "policy_abi": "none",
    "policy_parameter_count": 0,
    "numeric_mode": "longdouble",
    "real_type": "long double",
    "compiler": "clang",
    "build_target": "arb_evaluator_ld",
    "ipo_enabled": false,
    "native_tuning": false
  },
  "capabilities": ["summary", "full_trace", "atomic_sidecars",
                   "registered_grid_ranges"],
  "yb_modes": ["off", "active_2l"],
  "metric_schema": "twocrypto-summary-v1",
  "metric_fields": [
    "vp", "lp_xcp_profit", "apy", "apy_net", "apy_net_gm",
    "apy_net_gm30", "apy_net_gm60", "apy_net_gm90", "apy_net_gm30_floor_share",
    "apy_net_gm60_floor_share", "apy_net_gm90_floor_share",
    "apy_net_robust_90d", "avg_rel_price_diff", "max_rel_price_diff",
    "max_7d_rel_price_diff", "final_rel_price_diff", "detach_energy_ungated",
    "avg_imbalance", "tw_avg_pool_fee", "min_pool_fee", "max_pool_fee",
    "tw_real_slippage_1pct", "tw_real_slippage_5pct",
    "tw_real_slippage_10pct", "trades", "n_rebalances",
    "arb_guarded_loss_coin0", "yb_apy", "yb_apy_gm", "yb_apy_gm30", "yb_apy_gm60",
    "yb_apy_gm90", "yb_apy_gm30_floor_share", "yb_apy_gm60_floor_share",
    "yb_apy_gm90_floor_share", "yb_final_growth",
    "yb_fee", "yb_releverage_trades", "elapsed_ms",
    "total_notional_coin0", "lp_fee_coin0", "arb_pnl_coin0",
    "fee_capture_rate", "donations", "donation_coin0_total", "tvl_growth"
  ],
  "limits": {"max_inflight_batches": 1}
}
```

`--identity-json` emits the same identity-shaped record and exits.

Experimental policies may expose cumulative `policy_target_calls`,
`policy_actuator_holds`, and `policy_gate_rejections`. They are available in
full-summary metrics and full traces; `-1` means the policy has no counters.
The counters observe committed paths, roll back with hypothetical/reverted
transactions, and never affect policy decisions. A target call partitions into
an actuator hold, an LP profit-gate rejection, or a committed scale move.
These are research diagnostics, not state writes required by an onchain view.

### `open_session`

The request carries the evaluator-visible pool template and scenario inputs.
They are loaded once at admission.

```json
{
  "protocol": "curve_fx_eval",
  "type": "open_session",
  "request_id": "open-1",
  "session_id": "session-1",
  "template_path": "templates/pool.json",
  "scenario_id": "ethusd-2025",
  "price_feed_path": "data/ethusd-reports.npz",
  "market_path": "data/ethusd-1m-candles.json",
  "event_mode": "candles",
  "pool_index": 0,
  "n_candles": 0,
  "start_time": 0,
  "end_time": 0,
  "candle_filter": 0.0,
  "min_swap": 1e-6,
  "max_swap": 1.0,
  "dustswap_freq_s": 3600,
  "enable_slippage_probes": false,
  "yb_mode": "off",
  "yb_releverage_fee": 0.012,
  "yb_cash_multiplier": 1.0,
  "yb_initial_state": null
}
```

The market input gives one external price per event. There are two modes:

- **`event_mode="candles"`** (default) reads `market_path`, a JSON array of six
  numeric OHLCV fields per row (timestamps in seconds or milliseconds).
  - **Clock:** candles lie on one regular clock whose bin is the smallest
    timestamp step. Missing candles are empty bins.
  - **Input filters:** `candle_filter` clamps wicks and `n_candles` caps input
    rows.
- **`event_mode="block"`** reads per-block prices from `block_tape_path` (see
  **Block events**) and takes no `market_path`, `candle_filter` or `n_candles`.

**Events.** In the candle mode there is one event at each bin
end, `t0 + (i+1)*bin_s`, within `[start_time, end_time]`.
- **Price:** the bin's close, carried across empty bins.
- **Trace candles:** the bin OHLCV.
- **Exclusions:** bins overlapping an excluded range emit no event and do not
  move the carried price.

**Native arbitrage.** At each event the arbitrageur trades the pool against the
event price at most once, in any size, and keeps the size with the largest
profit net of `pool.costs.arb_fee_bps` (its external fee, default 0) and
`pool.costs.gas_coin0` (default 0). Report costs and report selection apply as
described below. The rules both actors obey are in
[`docs/arbitrage_rules.md`](../docs/arbitrage_rules.md).

**Block events.** `block_tape_path` accepts `.npz` from
`data/market/build_block_tape.py`: scalars `format_version` (uint32, 1), `t0`
(int64, `t0 % 12 == 11`) and `block_s` (int64, 12); `price_offsets_s` `[0..4]`
and `volume_offsets_s` `[0..2]` (int64); `price` float64 `[N, 5]`, the last trade
strictly before `B + o` for block `B = t0 + 12k` (NaN before the first trade);
and `volume` float64 `[N, 3]`, the base volume traded in `[B + o - 12, B + o)`.
- **Clock:** the pool runs on block time `B`; every actor's information ends at
  `B + d`, `d = arb_settle_offset_s` (0, 1 or 2, default 1).
- **Events:** one per block `B` within `[start_time, end_time]` whose row window
  `[B - 12, B + 4)` avoids every exclusion, timestamped `B` and priced
  `P(B + d)`. Trace candles are synthetic.
- **Trade price:** an optional `arb_price` float64 `[N]` (positive or NaN) is the
  price at which the native arbitrageur and `active_2l` trade at that block, for
  example the asset in the pool's stablecoin; NaN means neither trades there.
  Marks, fee valuation and metrics keep `P(B + d)`.
- **Rate oracle:** optional `oracle_live`, `oracle_cached`, `oracle_cached_ts`
  (float64 `[N]`) and `oracle_rule` (float64 `[3]`), all four or none; see
  **Rate oracle** below.
- **YieldBasis:** `active_2l` acts after native arbitrage at the same trade price.

**Entry threshold.** `pool.costs.entry_edge_bps` (default 1.5) admits native
arbitrage at an event only when the first unit's fee-inclusive edge against the
event price exceeds it: `max((1-f)·P/p, (1-f)·p/P) > exp(entry_edge_bps/1e4)`,
with `p` the pool spot, `f` its current fee and `P` the event price. It gates
entry only; sizing still maximizes profit net of `arb_fee_bps` and gas. At 0 the
test is not applied: any size with positive profit trades.

The remaining optional session controls are `user_swap_freq_s`,
`user_swap_size_frac`, `user_swap_thresh`, `event_cursor` (`scalar` or
`fast_skip`), and `enable_slippage_probes`. Slippage probes
are off unless explicitly enabled.

`excluded_time_ranges` optionally removes UTC Unix-second intervals from a
session, e.g. `[[1760054400, 1760140800]]` excludes 10 October 2025.
- **Format:** pairs are ordered, disjoint and half-open `[start, end)`. Source
  files are unchanged.
- **What is omitted:** events and price-feed samples inside a gap, so excluded
  prices or feeds cannot leak into the next day.
- **Execution:** no actors execute inside a gap. Pool/YB state is retained,
  calendar time and annualization are unchanged, and execution resumes at the
  next retained event; the net price jump across the gap remains.
- **Rejection:** an empty remaining event range is rejected.
- **Replay:** the optimizer records this setting in `run.json` and forwards it
  to exact replay.

With `trace_actions`, every `active_2l` fill logs `type="injected"`, `kind="yb_fill"`, `success`, `out0`/`out1` (its
input and output), the public pool state it left, and `yb_direction`, `yb_collateral`, `yb_debt` (projected),
`yb_stable_balance`, `yb_price` (LEVAMM `get_p`) and `yb_donation`. Arbitrage exchange actions also log
`balance0_after`, `balance1_after` and `D_after`.

`user_swap_size_frac` is the daily fair-TVL utilization fraction. Each scheduled
order has coin0-equivalent notional `fair_tvl * user_swap_size_frac *
user_swap_freq_s / 86400`, converted into the alternating input coin at the
current event price. Thus `1.0` means 100% attempted fair-TVL turnover per day,
not 100% of one reserve per swap. A due order waits for a block in which nothing
has touched the pool yet.

`yb_mode` is `off` or `active_2l`.
- `active_2l` uses `yb_releverage_fee` and `yb_cash_multiplier`, evaluates
  after native arbitrage at every event, and hedges at the trade price (the event
  price unless a block tape gives `arb_price`).
- Native CEX fees and gas are not charged to the YB actor.
- `yb_arb` is `levamm` (default: `active_2l` trades the fee-paying LEVAMM exchange) or `none` (it never trades).
- Summary valuation is hourly for GM accounting and once at the final endpoint
  for raw APY.

`yb_execution_bps` (default 5) makes `active_2l` value coin 1 at the event price
minus/plus that many bp (bid/ask): it closes short of the LEVAMM fee-band edge.
Each event admits at most one fill, with no cap on its size.

`yb_self_touch` (default false): without a fill at the pool as it stands, `active_2l`
first touches the pool (a tick without a report) in a block nobody touched yet, when
the price-scale step that touch asks for would open a fill. The touch is undone unless
a fill follows. The metric `yb_touch_fires` counts those fills.

`yb_min_net_profit_coin0` is a finite nonnegative session setting, default 1.0.
`active_2l` fills must clear it. Full-trace effective inputs expose
`run.yb_min_net_profit_coin0`.

`yb_initial_state` optionally replaces synthetic fresh-2L initialization. It is
a complete object with provenance fields `source_block`, `source_timestamp`, and
`block_hash`; common fields `leverage`, `fee`, `collateral`, `debt`, `rate`,
`rate_mul`, `rate_time`, `minted`, `redeemed`, `stable_balance`,
`lt_stable_balance`, and `killed`; and `stable_aggregator` and
`lt_donation_discount`. `active_2l` multiplies its LP oracle by
`stable_aggregator` (CryptopoolLPOracle: LP price times the crvUSD aggregator;
1 for fresh initialization), held at its seed value unless
`yb_stable_aggregator` or a block tape's rate oracle sets it. Quantities
are human-unit finite binary64 values. `debt` and `rate_mul` are the stored AMM
values at `rate_time`, rather than projected getters. When the checkpoint is
applied, its source block and timestamp must equal the native pool
`historical_state`; `rate_time` may not be later than the source timestamp.
Leverage is fixed at 2 and safety ratios are derived from it. Stable cash may
be zero.

`yb_stable_aggregator` (optional, `active_2l` and `event_cursor="scalar"` only) is
`{"t": [...], "price": [...]}` with strictly increasing integer Unix seconds and
positive prices: at each event the LP oracle reads the last price observed
strictly before it. It cannot be combined with a block tape's rate oracle.

A pool template's `historical_state.policy_state` may also carry `xp` (two
entries) and `D`, a report policy's committed geometry, and `report_price` with
`report_timestamp`, its stored report. Absent, the policy keeps the geometry the
pool initialized and no stored report.

### Debugging from equalized pool state

To isolate a single arbitrage decision, pass the pool pre-state as
`pool.historical_state`, set `pool.start_timestamp` and `pool.run.end_timestamp`
to the event second, and omit the session start override. Supply the matching
`pool.run.yb_initial_state` for leveraged replay. Use `scalar` with `full_trace`,
`trace_interval = 1` and `trace_actions = true`. Check the source block and
timestamp in `effective_inputs` before comparing the side, size and fee against
the chain. A batch can contain one candidate per checkpoint. Each candidate
starts independently. Extend the end timestamp to study drift between resets.

### Stopping and checkpoint fees

`early_stop_max_7d_rel_price_diff` (default 0: off) stops a run at the first
event where the worst 7-day mean relative gap between price scale and event
price exceeds it; `early_stop_ts` records that time.

With `active_2l`, the historical `fee` is authoritative. An explicitly supplied
conflicting `yb_releverage_fee`, including a candidate override, is rejected; an
omitted raw-protocol fee inherits the checkpoint value. `yb_cash_multiplier` and
donation-APY rate derivation apply only to fresh initialization. In `off` mode a
retained state object is validated but ignored.

```json
{
  "protocol": "curve_fx_eval",
  "type": "session_ready",
  "request_id": "open-1",
  "session_id": "session-1",
  "scenario": {"id": "scenario-1", "events_count": 14400,
                 "candles_count": 1440, "start_ts": 1704067200,
                 "end_ts": 1704153540}
}
```

`scenario_id` and `template_path` are required. `candles` requires
`market_path`; `block` requires `block_tape_path`. `price_feed_path` is
optional. The response contains one `scenario` object with event and candle
counts and the first and last event times.

### `evaluate_batch`

`metrics_format` is `object` or `array`, and defaults to `object`.
`metric_fields` optionally selects a non-empty, unique, order-significant subset
of the canonical fields advertised by `hello`; array format requires it.
Candidates carry a unique `ordinal`, a unique `candidate_id`, finite binary64
`policy_params`, and optional `pool_overrides`. Results are sorted by ordinal.

For swap-report policies, `pool_overrides.run.arb_report_rate` is a finite
probability in `[0,1]`, default `1`. Its grid axis is `pool.run.arb_report_rate`.
One fixed SplitMix64 draw keyed by original event ordinal selects report/no-report
before arb sizing; all probes and execution share that choice. Draws are shared
across candidates and independent of batch order, workers, and prior trades.
This is a per-opportunity probability, not a target fraction of executed swaps.
Reports use the attached causal price-feed sample when supplied, otherwise the
current event price. They are
cleared after the arb attempt and cannot be reused by YB, user swaps, or idle ticks.
An attached stale sample remains stale; no current timestamp is fabricated.
Policies without `USES_SWAP_REPORTS` retain their existing feed behavior.

The `report_lean` policy additionally retains the price and original
timestamp of the last committed report-assisted swap. Later native/YB/user swaps
can use this cache; clearing the per-attempt report context does not erase it.
Its fee is `(1 - w) * q + w * fallback`,
`w = sqrt(clamp(observation_age / relax_time_s, 0, 1))`,
where `q` is the base-plus-excess-capture fee capped at fallback. The native actor
compares a supplied report against withholding it by fully sized net profit;
only the selected executed branch can update report memory. Repeated or older
publications cannot replace the cached reference. Newly supplied reports still
pass the bank admission-age check (60 s); cached reports expire at `relax_time_s`.
Reports may come from an independent `price_feed_path`: CSV, or numeric NPZ
with `ts` (int64/float64 Unix seconds) and `price` (float64). The NPZ
reader preserves observation timestamps and requires positive prices and strictly
increasing timestamps. It shares the portable MiniZip/NPY decoder with block tapes.

An NPZ feed may add `rate_ts` and `rate` (float64, equal length, strictly
increasing times, positive rates) with a float64 scalar `bank_period_s`, all
three together: a report bank. Each newer delivered report is stored with the
latest rate sample strictly before its delivery block, and the pool reads the
bank's latest report times the rate's exponential average (e-folding time
`bank_period_s`) projected to the block, for the fee terms and the price scale
alike. The policy's stored report is rewritten from the bank at every block.

`pool.run.arb_report_max_age_s = 0` selects the latest independent report at or
before the event, retaining its actual age even across feed gaps. If no independent
feed is configured, the report is the current event price.

A positive `arb_report_max_age_s = W` searches all reports in `[event_time-W,
event_time]`, including reports between actor events. Each report is evaluated by
fully sizing the trade against the same pool and event price.
Selection maximizes executable net arbitrage profit, not the reported price or a
fixed-size fee. Withholding the report is also considered. Only the winning action
commits report memory and liquidity; policy admission rules still apply.

`pool.run.arb_report_count = N` selects the last N observations at or before
an event, including observations between actor events. N must be a whole number
in [0, 1024]; zero preserves the existing time-window mode. A positive count and
a positive `arb_report_max_age_s` are mutually exclusive. Count mode requires an
independent report tape and a swap-report policy. Fewer than N available past
observations uses all of them; future observations are never considered. Across
gaps, report count is not elapsed time: policies charge the original observation
age. Each candidate report and withholding are fully sized from the same state.
Cached-report policies require strictly newer timestamps to replace their cache.

`pool.run.arb_report_random_count = N` models an arb that can obtain just one
report from the latest N observations at or before each event. N is a whole
number in [0, 6]; zero disables this mode. The sampled observation is uniform
over the available last `min(N, available)` reports and is keyed by the original
event ordinal with a SplitMix64 stream independent of the report-offer draw.
Thus the choice is reproducible across candidates, workers, batch order, and
`scalar`/`fast_skip` cursors, while it can differ from event to event. Its true
publication timestamp determines the fee age. The arb fully sizes only the
sampled fresh-report action against withholding/its cached report; it does not
search the other N-1 fresh reports. Random count requires the independent report
tape and swap-report policy, and is mutually exclusive with positive
`arb_report_count`, positive `arb_report_max_age_s`, or a nonnegative offset.
The older `arb_report_count` best-of-N mode remains available for historical
experiment reproduction; new limited-availability scans use random count.

`pool.run.arb_report_offset = K` offers exactly one observation: `0` is the
latest report at or before the event, `1` is one report earlier, and so on.
Its default `-1` preserves count/window selection. A nonnegative offset is
mutually exclusive with positive count or time window. If fewer than `K+1`
past reports exist, no new report is offered. The arb still compares withholding
and its cached reference. The selected report's actual observation timestamp
sets its age, even when reports are separated by gaps.
Only the winning committed swap writes the reference; idle events do not refresh
it. Ties retain the withholding action when it was considered first.
`K = 2000 + L` (`L` in `[0, 23]`) offers every report published in
`[event - 12 s, event + L s]`; the arb sizes each and keeps the most profitable
(the rational report-picking arb). `K = 3000 + L` offers the latest report at
or before the event plus every report published in `(event, event + L s]`, so
`3000` equals `0`. Offsets `1000` through `1999` and `2024` through `2999` are
rejected.

`pool.run.keeper_report` selects a report keeper, a touch that carries the latest
report: `0` (default) none, report-less idle touches only; `2` makes the due idle
touch (`dustswap_freq_s` after the last pool touch) carry the latest report,
after the arbitrageur and in place of the report-less touch; `3` touches the
pool on a block nobody has touched yet once the stored report's observation time
or the last pool touch is `dustswap_freq_s` old, or once the latest report has
moved the policy's fallback fee from the stored one,
`|ln(latest / stored)| >= fallback_fee`. Mode `3` carries only a report the
policy admits: newer than the stored one, observed within
`[block - 60 s, block + 6 s]`. With a report bank, mode `3` delivers to the bank
once the bank's report is `dustswap_freq_s` old (or absent), on any block; its
dust touch needs an untouched block, and the fallback-fee move trigger is off.

`pool.run.end_timestamp` (a positive integer below 2^53, not before the run start)
ends a candidate's run: events after it are not processed and the run's metrics
end at the last event at or before it. `pool.run.yb_initial_state` replaces the
session's `yb_initial_state` for that candidate (the same object).

The `report_lean` policy uses nine parameters: base fee, capture, fallback fee,
relax time, fast and slow EMA half-lives, trend gate, step cap and report
lifetime. A touch's price-scale observation is the report (the one submitted
with the touch, else the stored one) while its age is below the report lifetime,
else the pool's spot stored by the previous update; it is clamped to
`[scale / 2, 2 scale]`. Lifetime `0` always uses the previous spot.
The lifetime must be between 0 and 14,400 seconds. The step cap is at most 60 bp.
Its fee component computes `q = min(F, base + capture*max(edge-base,0))`, then
`(1-w)*q + w*F` with `w = sqrt(clamp(age / relax, 0, 1))`. No usable reference, a
reference more than 6 s ahead, or age at/above the relax time returns fallback.
The same effective submitted-or-cached reference and aging formula govern its
context sizing floor. New submissions do not reset the observation timestamp.

`event_cursor="fast_skip"` is an opt-in optimization for YB off
or `active_2l`. It bypasses an event only when neither the event price clears the native floor gate
nor the active YB fee-band gate accepts at the bin close. The cursor does not extrapolate quiet prices across a block.

The YB gate uses the same marginal LP quote as full sizing. It rejects only when
neither fee-adjusted direction crosses the external LP bid/ask, ignoring
nonnegative fixed and add-liquidity costs (a conservative relaxation). Actual
execution always retains full sizing, costs, and state rollback.

The first observation at or after each mandatory deadline is unskippable:
`last_pool_touch + dustswap_freq_s`, periodic donation/user schedules where
enabled, existing hourly/daily metric samples, and the final observation. A trade
at the dust deadline still takes precedence over an idle tick, exactly as in
scalar mode. Skipping does not advance debt state; projected debt and subsequent
interest/donation settlement continue to use the full actual elapsed time.

Fast-mode detailed traces contain fewer inactive observations. Use scalar for
full chronological replay. The cursor preserves current summary sampling
deadlines rather than inventing approximate interest or donation updates.

Detailed trace rows also expose optional `policy_base_fee`,
`policy_fallback_fee`, and `policy_fee_signal`. Policies may implement the
read-only `fee_diagnostics(state, params, timestamp)` hook to populate them.
Fees are fractions; signal units are policy-specific. A value of `-1` for the
base/fallback means diagnostics are unavailable. Summary grids never evaluate
this hook. These projected controller parameters differ from the existing
`fee` field, which is a small corrective-swap quote.

Native arbitrage applies a conservative fee-floor gate before report selection.
It tests the event price in both directions. If neither direction can cover the
global fee floor, only native quote sizing is bypassed; YB decisions,
accounting, metrics, and due idle ticks still process that event.

`arb_report_rate` controls whether submitting a report is an available action.
`W` is separate from the policy's fee-inflation lifetime. Historical search is a
myopic best response, not a multi-transaction adversarial strategy solver.


### Close, shutdown, and errors

```json
{"protocol":"curve_fx_eval","type":"close_session","request_id":"close-1","session_id":"session-1"}
```

The response is `session_closed` with the same `request_id` and session ID.
`shutdown` has only `protocol`, `type`, and `request_id`; the process exits
successfully after flushing prior frames.

Errors retain the request ID where available:

```json
{"protocol":"curve_fx_eval","type":"error","request_id":"batch-1",
 "scope":"candidate","error_code":"INVALID_ARGUMENT",
 "message":"provide either candidates or a registered grid_id with ranges","details":{}}
```

Unknown fields are rejected. Invalid JSON, missing paths,
invalid direct inputs, non-finite numeric inputs, duplicate candidate IDs/ordinals,
and session mismatches are reported as errors without changing the active
session.


### Rolling geometric-mean APY

`apy_net_gm30`, `apy_net_gm60`, `apy_net_gm90` (pool net growth, the series of
`apy_net`), `xcp_apy_gm30`, `xcp_apy_gm60`, `xcp_apy_gm90` (standalone pool XCP
growth) and `yb_apy_gm30`, `yb_apy_gm60`, `yb_apy_gm90` (YB growth, the series
of `yb_apy`) share one rule. Each hour, once a full window exists, the window's
annualised return is taken, a window with a non-positive return counting as
`1e-20`; the metric is the geometric mean over all windows of the run. The
matching `_floor_share` is the share of windows floored; both are `-1` when no
full window exists (or, for the YB family, YB is off). Samples use the latest stored
observation at or before the window boundary and annualize by actual elapsed time.
`apy_net_gm`, `xcp_apy_gm` and `yb_apy_gm` are the 90-day values under their family names.

The XCP series is `(virtual_price / vp0) * (totalSupply / supply0) * exp(-(donated_supply_log - donated_log0))`
from the loop start, sampled on the `apy_net_gm` hourly clock. Its endpoint is
`xcp_growth_apy`; unlike `lp_xcp_profit`, it falls when toward-spot steps burn
seeded donation shares. `xcp_apy_gm30_60_90` is the cube root of
`xcp_apy_gm30 * xcp_apy_gm60 * xcp_apy_gm90`, or `-1` unless all three are positive.

### YieldBasis book valuation at par

`yb_apy_par` and `yb_final_growth_par` value the same recorded collateral and
projected debt with the LP oracle divided by the actor's live crvUSD aggregator.
The nonlinear YB valuation is recomputed before normalization and rolling returns;
neither APY nor growth is simply divided by the rate. Each series uses its own
initial mark and the existing price-scale/leverage normalization.

`yb_apy_par_gm30`, `yb_apy_par_gm60`, `yb_apy_par_gm90` and the `yb_apy_par_gm`
90-day alias use the original YB hourly sampling clock and window rules. Matching
`30/60/90_floor_share`, `30/60/90_worst`, and `60_worst_end` suffixes are exposed
under the `yb_apy_par_gm` prefix. APY/final growth also sample the run endpoint,
without adding an extra rolling window.

`yb_par_valid` is 1 for an initialized, valid par mark; 0 if active YB has not
initialized or a nonpositive/nonfinite sampled mark has occurred; and -1 when YB is off.
An invalid par mark is permanent for that run: all par return summaries become
unavailable (-1, with worst-window end 0), rather than silently skipping the loss
or rebasing later. A valid mark can still have unavailable rolling metrics until
their full window exists. These diagnostic metrics do not change trades, actor
state, gap/stop gates, or the existing book metrics. They are a current-state
valuation at crvUSD = 1, not a forecast of future redemption value.

Full traces also carry `yb_growth_par` and `yb_par_valid` at each recorded row.
The growth is the online tracker's normalized series, not rebased to the first
displayed row. Traces also carry `yb_lt_stable_balance` (pending LT cash) and
`yb_stable_aggregator` (the aggregator price the LP oracle read). Without an
event feed (always in block mode), `p_price_feed` carries the report bank's rate
average, or else the policy's stored report times its driver ratio (0 without one).

### Rate oracle

A block tape's rate oracle models a cached crvUSD rate that a report delivery
reads. At each block the cache is the newer of this run's own write and the
cache other writers left (`oracle_cached`, written at `oracle_cached_ts`). A
delivery reads the cache unless it is older than the age limit: `oracle_rule[0]`
seconds while the cached rate is within `oracle_rule[2]` of 1, `oracle_rule[1]`
seconds otherwise. Then it reads `oracle_live`, which is stored once a report is
actually delivered (`oracle_refreshes` counts these). An `active_2l` fill also
writes the live value; the first write in a block stands. The policy's fee terms
read reports divided by the rate; the price-scale driver observes the undivided
report. The `active_2l` LP oracle follows `oracle_live` at every event.

### Report-selection diagnostics

`arb_offered_report_trades` / `arb_withheld_report_trades` count successful
arbitrage swaps in report-capable policies whose winning context respectively
contains an offered report / withholds it. These describe the selected action,
not an independent count of newly accepted oracle observations. Their sum is
`trades` for report-capable policies; both are zero for non-report policies.
The diagnostics add no valuations or simulation passes.

`yb_price_scale_hourly_qv` is the annualized sum of squared log price-scale
changes on the same settled hourly sampling clock used by the YB GM metrics:
`sum(log(scale[i]/scale[i-1])^2) * 365 days / sampled_elapsed_seconds`.
It is variance per year (not volatility); take its square root for annualized
volatility. Returns -1 when YB is off or fewer than two distinct-time samples
exist. It follows the run's event availability and truncation, excludes the
partial final hour, and adds one log calculation per hourly YB sample. It is a
diagnostic, not a yield adjustment or a substitute for the GM metrics.

### Post-trade pressure research diagnostics (2026-09-25)

New YB summary metrics are `yb_external_equity_eth`, `yb_external_growth_eth` and
`yb_external_max_drawdown_hourly`. They value LP collateral at external NAV,
subtract projected debt, include pending LT cash, and divide by the external
coin0/coin1 price. Names target the ETHUSD research scenario (coin1=ETH). Growth
starts at the initial pre-trade mark; drawdown samples the settled hourly clock
plus endpoint, not every event. Negative equity is retained. The existing
`yb_apy_gm30`/60/90 metrics and their valuation are unchanged. Missing/disabled YB
uses−1. Stopped histories do not represent full-period endpoint returns.

For policies exposing post-trade pressure state, detailed traces also include
`policy_pressure_base`, `policy_pressure_fallback` (projected fee-unit pressure),
`policy_pressure_fresh_bumps` and `policy_pressure_cached_bumps` (cumulative
certified-swap counts). Unsupported policies use−1. Zero-gain controls can count
certified swaps without changing pressure. These trace observations never mutate
state and are not evaluated in summary grids. `policy_fee_signal` remains the
policy-defined diagnostic (base pressure for the pressure policy).
