# Changelog

All notable changes to ABIDES-NG (post-fork) are documented here. The
format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and versioning follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Entries dated **2021-* and earlier** are inherited verbatim from the
upstream `abides-jpmc-public` project and are preserved for historical
reference.

---

## [0.1.0] - Unreleased

### Fixed

- **`fill_rate_pct` capped at 100 %** — `compute_rich_metrics` previously counted
  `ORDER_EXECUTED` log events rather than unique order IDs, causing market and limit
  orders that sweepN price levels to report `fill_rate_pct = N × 100 %`. Fixed by
  deriving per-agent executed-order counts from `_order_tracker` (unique `order_id`
  values with `filled_qty > 0`). The `order_to_trade_ratio` is unaffected: it correctly
  uses fill-event counts per MiFID II RTS 9 semantics.
- **`compute_sharpe_ratio` returns `None` for near-zero std** — the exact-zero guard
  (`std_r == 0.0`) did not catch floating-point near-zero standard deviations produced
  by sparse equity curves, causing Sharpe values of 200 + for AMMs and other infrequently-
  trading agents. Added a relative epsilon check: `std_r < 1e-9` or
  `std_r < |mean_r| × 1e-4` also returns `None`.
- **`compute_vpin` call in demo notebook** — the notebook passed `list[TradeAttribution]`
  directly to `compute_vpin`, which expects `Sequence[tuple[int, int, int]]`
  `(price_cents, quantity, time_ns)`. Because Pydantic v2 models are iterable as
  key-value pairs, the internal `for fill_price, qty, fill_time in fills:` raised
  `ValueError: too many values to unpack (expected 3)`. Fixed by converting trades to
  tuples before the call and storing the scalar `float | None` return value.
- **`OrderBookSnapshotMemorySink.as_book_log2()` allocating numpy arrays per snapshot** —
  the sink was calling `np.array(b)` and `np.array(a)` for every snapshot entry,
  producing hundreds of thousands of transient array allocations during `_extract_result`.
  The generator now yields raw Python lists; callers that need numpy can wrap them
  locally.
- **O(N × M_total) equity-curve extraction** — `_extract_equity_curve()` was called once
  per trading agent, each call invoking `InMemorySink.agent_log()` which scanned all
  event-type buckets. With 85 agents and hundreds of thousands of events this dominated
  the post-simulation extraction phase. Replaced with a single O(M_fillpnl) pass over
  the `FILL_PNL` bucket via `InMemorySink.events_of_type()`.
- **`compute_resilience` O(n²) worst case** — the inner recovery-search loop was a
  Python `for` loop over remaining spread observations. In a one-sided market where
  shocks never recover, this degraded to O(n²). Replaced with `np.nonzero()` for an
  O(n) C-speed scan.

### Added

- **Self-trade prevention (STP)** — `ExchangeConfig.self_trade_prevention` accepts
  `"cancel_newest"` (default, FIX CN), `"cancel_oldest"` (FIX CO), or `"none"`.
  Incoming agents receive `OrderRejectedMsg(reason=SELF_TRADE)`; cancelled resting
  agents receive `OrderCancelledMsg`.
- **`SimulationConfig.to_builder()` / `SimulationBuilder.from_config(config)`** —
  round-trip a config back to a builder for incremental modification and re-compilation.
- **`SimulationBuilder.to_dict()`** — serialise the builder's current state to a plain
  dict for inspection or snapshot comparison.
- **Individual market-field setters** on `SimulationBuilder` — `.ticker()`, `.date()`,
  `.start_time()`, `.end_time()`, and `.opening_price()` adjust a single market field
  without replacing the full `MarketConfig`.
- **`AgentRegistry.name_for_class(cls)`** — look up the registered agent name for a
  given config class.
- **`EventType` StrEnum** — all statically-known `logEvent` event-type strings are now
  typed enum members. Existing DataFrame comparisons and log-parsing code require no
  changes.
- **Runtime validation in `Agent.logEvent()`** — passing an unregistered string emits a
  `UserWarning`, surfacing typos that were previously silent.
- **Order rejection pipeline** — `OrderRejectedMsg` and `RejectReason`
  (`INVALID_QUANTITY`, `INVALID_PRICE`, `UNKNOWN_SYMBOL`, `SELF_TRADE`) are re-exported
  from `abides_markets`. `TradingAgent.on_order_rejected(order_id, reason)` is an
  overridable hook. `SimulationResult.rejected_order_logs()` returns a dedicated
  `RejectedOrderLogsSchema` DataFrame. `OrderLifecycle.rejection_latency_ns` records
  submission-to-rejection elapsed time.
- **Declarative event-sink configuration** — `SimulationMeta` accepts `event_sinks`,
  `log_root`, `show_trace_messages`, and `disable_event_log_for`. A discriminated
  `SinkConfig` family (`MemorySinkConfig`, `BZ2PickleSinkConfig`, `ParquetSinkConfig`,
  `OrderBookSnapshotMemorySinkConfig`, `OrderBookHistoryMemorySinkConfig`) wires any
  sink layout through config without touching the `Kernel` API.
  `SimulationBuilder.event_sinks(*sinks)` offers a typed shortcut. When
  `event_sinks is None` (the default), behaviour is unchanged.
- **`ConfigError`** — raised by the compiler when an explicit `event_sinks` list
  conflicts with `exchange.book_logging=True`, references an unknown symbol, or requests
  `ParquetSinkConfig` without `pyarrow` installed.
- **Complete event payload schema registry** — `EVENT_TYPE_SCHEMA` is a frozen registry
  of every shipped event type with typed field schemas. New schemas: `FILL_PNL`,
  `IMBALANCE_PAYLOAD`, `CIRCUIT_BREAKER`. `ParquetSink` now builds one typed Arrow
  schema per registered `PayloadSchema`.
- **`HOLDINGS_UPDATED` delta stream** — reshaped to `(symbol, delta_qty, qty_after,
  cash_after_cents)`. New `abides_markets.utils.reconstruct_holdings(rows)` folds a
  delta stream back into a holdings snapshot.
- **`Order.to_payload_tuple()`** — returns the 11-field positional tuple aligned with
  the `ORDER_EVENT` schema, with an `order_kind` discriminator per subclass.

### Changed (Breaking)

- **`SimulationBuilder.from_template()` → `apply_template()`.**
- **`SimulationBuilder.enable_agent()` requires a typed config instance.** Old:
  `.enable_agent("noise", count=10, computation_delay=200)`. New:
  `.enable_agent(NoiseAgentConfig(computation_delay=200), count=10)`.
- **`SimulationBuilder.oracle()`, `.exchange()`, `.latency()`, and `.meta()` accept
  typed instances only**, not keyword dicts.
- **`Kernel.__init__` no longer accepts `log_root`.** Pass a
  `BZ2PickleLogWriter(root, dir)` as `log_writer=...` directly. The `compile()` /
  `run_simulation()` path is unaffected.
- **Order-lifecycle event payloads** — every event in the `ORDER_EVENT` family now ships
  an 11-field positional tuple (from `order.to_payload_tuple()`) instead of
  `order.to_dict()`. `parse_logs_df()` projects the tuple into the same named columns.
- **`Side` and `TimeInForce` are now `IntEnum`.** Wire payloads carry the integer value;
  use `Side.legacy_str()` / `TimeInForce.legacy_str()` for human-readable rendering.
- **Spread and trade payloads** — `BEST_BID` / `BEST_ASK` now ship `(symbol, price,
  qty)`; `LAST_TRADE` ships `(symbol, avg_price_cents, qty)`. CSV-in-string payloads
  are gone.
- **`CIRCUIT_BREAKER_TRIPPED`** now ships `(reason, value)`. **`MARK_TO_MARKET`** now
  ships a bare integer (cents) under the `CASH` schema.
- **`EXECUTION_SUMMARY`, `SLICE_DECISION`, `POV_SUMMARY`, `AMM_FLATTEN`, `FILL_PNL`,
  `MKT_CLOSED`** now ship the positional tuple / `EMPTY_PAYLOAD` form mandated by their
  registered schemas.
- **Book-sink configs use singular `symbol: str | None`** instead of
  `symbols: list[str] | None`. For multi-symbol capture, supply one config per symbol.

### Removed

- **`ExternalDataOracleConfig`** — subclass a concrete oracle config or open a feature
  request for a supported extension point.
- **`SimulationBuilder.oracle_instance()`** and the `oracle_instance=...` parameter on
  `compile()` / `run_simulation()` — the external-oracle injection escape hatch is gone
  with no replacement in this release.
- **`OrderBookSnapshotMemorySinkConfig.sampling`** — was silently ignored; configs that
  set it are now rejected by `extra=forbid`.

### Deprecated

- **`Order.to_dict()`** — call `order.to_payload_tuple()` in new code.
- **`OrderBook.book_log2` / `OrderBook.history`** — read from the corresponding
  `EventSink` instead.
- **Direct `agent.log` access** — use `kernel.event_bus.in_memory_sink.agent_log(agent_id)`.
- **`BZ2PickleLogWriter` / `BZ2PickleSink`** — emit a `DeprecationWarning` on
  construction; migrate to `ParquetSink`.
- **`Agent.logEvent(append_summary_log=True)`** — register a custom `EventSink` on
  `Kernel.event_bus` instead.

### Fixed

- **`_extract_equity_curve` silent data loss** — `InMemorySink._reconstruct_payload()`
  returns positional tuples (not dicts) for multi-field schemas. The equity-curve
  extractor in `runner.py` now handles both tuple/list payloads (current format) and
  dict payloads (legacy), so `AgentData.equity_curve` and derived Sharpe ratios are
  no longer `None` for every agent.
- **VPIN cell in demo notebook** — `compute_vpin()` returns a scalar `float | None`,
  not a `(values, times)` tuple. The demo notebook VPIN cell now converts
  `TradeAttribution` objects to the expected `(price_cents, qty, time_ns)` tuples,
  calls `compute_vpin` correctly, and builds the per-bucket time-series manually.
- **Agent dashboard Sharpe box-plot** — replaced deprecated `labels=` keyword with
  `tick_labels=` (matplotlib ≥ 3.9) and added guards for the case where all agents
  have fewer than 31 fills (Sharpe undefined).

- **Unknown-symbol orders** — `ExchangeAgent` now emits `OrderRejectedMsg(UNKNOWN_SYMBOL)`
  on every order-lifecycle path (limit, market, cancel, partial-cancel, modify, replace,
  stop) instead of dropping silently.
- **`ExchangeAgent` bus leak** — query and subscription receipts now emit `EMPTY_PAYLOAD`;
  unrecognised message types are dropped with a logger warning rather than pushing a raw
  `Message` object onto the bus.
- **Sink finalisation on error** — `Kernel.run()` calls `terminate()` in a `finally`
  block, ensuring `EventSink.on_simulation_end()` callbacks fire even when the runner
  raises.
- **`AdaptivePOVMarketMakerAgent` stall** — the agent no longer goes permanently silent
  when a spread query returns an empty book; wakeup is rescheduled unconditionally after
  each query cycle.
- **`InMemorySink` column collision** — the `"agent_id"` payload field in `BOOK_LIMIT`
  and `BOOK_EXEC` schemas was renamed to `"submitter_id"`; a runtime guard now raises
  `ValueError` on any schema/common-column name overlap.
- **Windows console encoding** — `scripts/risk_eval.py` encodes warning text to ASCII
  before printing, preventing `UnicodeEncodeError` on cp1252 terminals.

---

## Pre-rename history

Entries below describe work done while the project was a private
detached fork (internal versions through `v2.6.0`). They are preserved
for provenance. Corresponding git tags are retained under the
`archive/` prefix.

---

## [2.6.0] — 2026-05

### Changed
- **Breaking:** distribution renamed from `abides` to `abides-ng` on
  PyPI. Import paths (`abides_core`, `abides_markets`, `abides_gym`)
  are unchanged.
- Documentation site moved to MkDocs Material; published from `main`
  via GitHub Actions.

### Fixed
- Numerous correctness fixes across the agent suite — see git history
  for details.

---

## [2.5.8] — 2026-04

### Added
- `SimulationResult.get_agents_by_category()` helper.

## [2.5.7] — 2026-04

### Added
- Per-agent execution-quality metrics surfaced on
  `compute_rich_metrics()`.

## [2.5.6] — 2026-04

### Added
- VPIN (Easley et al. 2012) added to the microstructure metrics
  surface.

### Fixed
- Edge cases in trade-attribution bucketing under thin liquidity.

## [2.5.4] — 2026-04

### Added
- MiFID II RTS 9 market-wide order-to-trade ratio
  (`MicrostructureMetrics.market_ott_ratio`).
- Spread-resilience indicator (Foucault, Pagano & Röell 2013).

### Fixed
- Adverse-selection window alignment for sub-second horizons.

## [2.5.3] — 2026-04

### Added
- `ResultProfile.FULL` exposes raw event logs (`SimulationResult.logs`)
  as a parsed DataFrame.
- Declarative config templates for thin-liquidity and volatile-regime
  scenarios.

### Changed
- Config validation messages now point at the offending field path.

## [2.5.2] — 2026-04

### Added
- `compute_rich_metrics(include_fills=True)` returns per-fill
  attribution and VWAP slippage.

### Fixed
- `BaseAgentConfig._prepare_constructor_kwargs()` propagates non-
  serializable strategy instances correctly.

## [2.5.1] — 2026-03

### Changed
- Lower per-message overhead in the kernel hot path.

### Fixed
- Several test-only fixtures that leaked state between runs.

## [2.5.0] — 2026-03

### Added
- **Execution agents:** TWAP, VWAP, and POV implementations with
  declarative scheduling and order-rate caps.
- **Time-in-force order types:** `IOC`, `FOK`, `DAY`.
- **Exchange-side stop orders** with deterministic trigger semantics.
- **Market-maker enhancements:** configurable inventory bands and
  quote-skew under inventory pressure.
- **Trade attribution** exposed on `SimulationResult.markets`.

## [2.4.0] — 2026-03

### Changed
- **Breaking:** RNG hierarchy reworked to SHA-256 identity hashing —
  adding or removing an agent no longer shifts the random draws of
  any other agent. Per-worker seeds in `run_batch` are now
  composition-invariant.

## [2.3.0] — 2026-03

### Added
- Human-readable units in declarative config (`"100ms"`, `"30s"`,
  `"$10.00"`).

## [2.2.1] — 2026-03

### Changed
- Internal code-quality pass; no behaviour changes.

## [2.2.0] — 2026-03

### Added
- **Risk controls:** declarative position limits, drawdown kill-switch,
  and order-rate caps enforced at order entry.
- **Oracle redesign:** every `MarketConfig` must explicitly choose an
  oracle (or `oracle: null`). `ValueAgent` auto-inherits oracle
  parameters. External-data oracles are injected via
  `builder.oracle_instance(...)`.
- `compute_rich_metrics()` first release: Sharpe, max drawdown, mean
  spread, LOB imbalance.

### Changed
- All constructor-side defaults aligned with their config-side
  counterparts.
- Order-management hot path vectorised.

### Fixed
- Off-by-one in the closing-cross fallback when no oracle is present.

## [2.1.0] — 2026-03

### Changed
- Code-quality pass; type annotations modernised to `X | None` syntax
  (Python 3.12+).

## [2.0.0] — 2026-03

### Fixed
- **Breaking:** several long-standing correctness bugs in
  `MeanReversionAgent`, `ValueAgent`, and `MeanRevertingOracle`.
  Results from earlier versions are not directly comparable.

## [1.3.0] — 2026-03

### Added
- **Declarative configuration system:** `SimulationConfig`,
  `SimulationBuilder`, agent registry, YAML / JSON serialisation,
  composable templates.
- `run_simulation()` and `SimulationResult` as the recommended entry
  points.

### Changed
- **Breaking:** project renamed in source from upstream layout.

## [1.2.0] — 2026-03

### Changed
- Hot-path performance improvements in message dispatch and order-book
  matching.

### Fixed
- Multiple correctness fixes carried over from the upstream backlog.

## [1.1.0] — 2026-01

First release after forking the archived `abides-jpmc-public` project.

### Added
- `POVExecutionAgent` implementation (referenced in upstream RMSC03
  but never shipped).

### Changed
- Modernised dependency stack: Python 3.12+, NumPy 2.x, Pandas 2.x,
  Gymnasium (replaces deprecated Gym), Ray 2.40+, SciPy 1.14+,
  matplotlib 3.9+. `pomegranate` removed.

### Fixed
- `version_testing` regression suite restored; hard-coded commit
  comparisons removed.

---

## 2021-10-15 Release

### New Features
- WandB + rllib custom metrics + background V2 + autocalib (PR #86)

### Other Changes
- Code cleanup for open source release (PR #87, #88, #90)
- Separation Gym core into markets and true gym core (PR #91)


## 2021-09-28 Release

### New Features
- Order book state subscriptions and alerts (PR #73)
- ABIDES-gym (PRs #77, #79, #82)
- Event data subscriptions (PR #81)
- Background Agents v2 + wandB scripts (PR #85)

### Other Changes
- Optimise agent event log data structures for memory use (PR #74)
- Feature marketreplay realdata2 (PR #75)
- Replace use of pd.Timestamp with raw ints (PR #76)
- Simplify kernel initialisation (PR #80)
- Add message batches (PR #83)

### Bugs Fixed
- Fix debug message for modify order msg (PR #72)
- Fix Order Book Imbalance subscription (PR #78)


## 2021-07-27 Release

### New Features
- Add price to comply order types (PR #64)
- Add insert by ID option for limit orders (PR #68)

### Other Changes
- Improve abides-cmd and config layout (PR #62)

### Bugs Fixed
- Fix the place order of MM to not place order of size 0 when backstop qty = 0 (PR #63)
- Fix attempts to cancel MarketOrders (PR #65)
- Remove placing orders when size is 0 (PR #66)
- Add test for negative price on limit orders (PR #67)
- Fix regression tests (PR #69)
- Fix r_bar types (PR #70)
- Fix end of day mark to market (PR #71)


## 2021-06-29 Release

### New Features
- Add hidden orders to order book (PR #56)
- Use built-in Python logging library (PR #57)

### Other Changes
- Reorganise directory layout (PR #54)
- Add initial pre-commit hooks and RMSC unit test (PR #58)
- Update generated documentation to work with refactored code layout (PR #59)
- Replace is_buy_order flag with Side.BID or Side.ASK enum (PR #60)

### Bugs Fixed
- Correcting markToMarket function to multiply by shares (PR #61)


## 2021-06-15 Release

### New Features
- Add transacted volume and L1 and L3 data subscriptions (PR #42)
- Change message types to use dataclasses (PR #45)
- Add replaceOrder command to OrderBook (PR #48)

### Other Changes
- Refactor subscription message and data classes (PR #42)
- Simplify market order handling code by removing limit order creation (PR #43)
- Use a flat data structure to store order history (PR #44)
- Simplify handleLimitOrder (PR #46)
- Refining message stream logging and orderbook log2 (PR #47)
- Add more unit tests for OrderBook (PR #49)

### Bugs Fixed
- Fix NoiseAgent and Value agent random seed sources (PR #50)
- Fix various Message class issues (PR #51)


## 2021-06-01 Release

### New Features
- Initial OrderBook unit tests (PR #39)
- New order book data getting methods (L1, L3 data) (PR #40)

### Other Changes
- OrderBook history and tracking now optional (PR #27)
- Removed unused ExchangeAgent code (PR #30)
- Reduce number of Python deepcopies (PR #32)
- General tidy of Order classes (PR #38)
- Add warning if invalid arguments passed to abides_cmd (PR #41)

### Bugs Fixed
- Fix RMSC03 spec documentation (PR #35)
- Fix version testing script timer (PR #36)


## 2021-05-18 Release

### New Features
- Automatically generated documentation using Sphinx-Doc (PR #18)
- Developer guide in documentation with best practices (PR #18)

### Other Changes
- Improved documentation strings in code (PR #18)
- Type annotations added for most files (PR #18)
- Faster deepcopy of orders (PR #21)
- Simplified order ID generation (PR #25)
- Agent class 'type', 'name' and 'RandomState' parameters now optional (PR #26)

### Bugs Fixed
- Correction of type errors in Noise agent (PR #23)
- Noise calculation error fix (PR #17)
