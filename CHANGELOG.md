# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.3.1] - 2026-12-23

### Fixed

- `find_devices()` returns a failed result instead of raising when the
  NI-DAQmx driver isn't installed or doesn't support the platform.
- The Postgres sink's log-safe connection description is now a valid URI
  (`postgres://host:port/db.schema`). It still leaves out the user name and
  password.

### Changed

- Requires `anyio` 4.14 or newer.
- The documentation link on PyPI points to the current docs site,
  <https://nidaqlib.graysonbellamy.dev/>.

## [0.3.0] - 2026-05-15

### Unified API (v1)

Cross-library API alignment with the sibling instrument libraries
(`alicatlib`, `sartoriuslib`, `watlowlib`). No deprecation aliases —
old names are removed.

#### Added

- `find_devices() -> list[DiscoveryResult]` (replaces `list_devices()`)
  with `DiscoveryResult` / `NIDaqDiscoveryResult` matching the shared
  §B shape (`ok`, `port`, `address=None`, `protocol=None`, `device_info`,
  `error`, `elapsed_s`). Never raises — enumeration failures surface as
  a single `ok=False` row.
- `Recording[T]` wrapper (`stream`, `summary`, `rate_hz`) replaces the
  `(stream, summary)` tuple from `record()` / `record_polled()`. Sync
  facade mirrors this as `SyncRecording[T]`.
- `PollSource` Protocol and `PollSourceAdapter(session)` for wrapping a
  polled `DaqSession` into the uniform `poll(names) -> Mapping[str,
  DeviceResult[DaqReading]]` shape. `record_polled()` accepts any
  `PollSource` in addition to the existing session/manager sources.
- `NIDaqTransientError` — new exception class for retry-safe NI codes.
  Initial set: `{-200279, -200284}`. Extend via PR as new codes surface.
- `DaqSession.snapshot()` returning `NIDaqSnapshot` (extends new
  `DeviceSnapshot` shared base). I/O-free — built from the cached
  `DeviceInfo` captured at configure time.
- `TaskState` enum (`CREATED` / `CONFIGURED` / `RUNNING` / `STOPPED` /
  `CLOSED`), exposed on `DaqSession.task_state()` and `NIDaqSnapshot`.
- `DaqSession.recoverable_error_count` public counter, incremented when
  the recorder swallows a `NIDaqTransientError` under
  `ErrorPolicy.RETURN`. Resets on every `configure()`.
- `nidaqlib.reading_to_row` and `nidaqlib.block_to_rows` promoted to
  top-level public exports. `block_to_rows` returns
  `list[dict[str, ScalarValue]]` directly with per-sample `t_mono_ns`
  / `t_utc` reconstructed from `block.block_period_ns`.
- `nidaqlib.units.to_pint(unit)` — lossy-by-design unit-string helper
  covering `TemperatureUnits` plus a passthrough table for common
  voltage / current / frequency / pressure strings.
- `ProtocolKind(StrEnum)` (no members) — stub type carried on
  `ErrorContext.protocol` for cross-library shape uniformity.
- `nidaqlib.testing.NIDaqFakeBackend` alias for `FakeDaqBackend`.

#### Changed (breaking)

1. **`list_devices` removed.** Use `find_devices()`; returns
   `list[DiscoveryResult]` instead of `list[DeviceInfo]`.
2. **`nidaqlib.sinks.base.reading_to_row` private path removed.**
   Import from `nidaqlib` directly.
3. **`block_to_long_rows` renamed in place to `block_to_rows`** and
   promoted to top-level. Return type changes from `Iterator[DaqSample]`
   to `list[dict[str, ScalarValue]]`.
4. **`DaqSample` class removed.** No internal caller remains after
   `block_to_rows` returns dicts; row-oriented sinks accept
   `Sequence[DaqReading]` only.
5. **`DaqReading` / `DaqBlock` timestamp standardization**:
   - Renamed `monotonic_ns` → `t_mono_ns` on both.
   - Added `t_utc: datetime` and `t_midpoint_mono_ns: int | None`.
   - Removed `DaqReading.midpoint_at` (now `t_utc`).
   - Added `DaqBlock.block_period_ns: int | None`; removed
     `DaqBlock.dt_s` (use `block_period_ns / 1e9`).
   - `DaqBlock.sample_rate_hz` is now a `@property` derived from
     `block_period_ns`.
   - Block provenance fields (`task_started_at`, `t0`, `read_started_at`,
     `read_finished_at`, `elapsed_s`) retained.
6. **`ErrorContext.operation` renamed to `command_name`.** All ~30 call
   sites updated. New base fields: `port`, `address=None`,
   `protocol=None` (always `None` for NI).
7. **NI error code `-200284` reclassified** from `NIDaqTimeoutError` to
   `NIDaqTransientError`. Callers catching `NIDaqTimeoutError` for this
   code switch to `NIDaqTransientError` (or the common base
   `NIDaqError`).
8. **`DeviceResult.name` field removed.** The mapping key already names
   the task. New classmethod factories `DeviceResult.success(value)` /
   `DeviceResult.failure(error)`.
9. **`record()` and `record_polled()` yield `Recording(stream, summary,
   rate_hz)`** instead of `(stream, summary)` tuples. Sync wrappers
   yield `SyncRecording[T]`.
10. **Sink simplification**: `SampleSink` Protocol and `sample_to_row`
    removed. `SqliteSink` and `PostgresSink` drop `table_samples` (only
    `table_readings` and `table_blocks` remain).

#### Fixed

- `find_devices` no longer raises on cDAQ chassis modules that return
  `-200197` ("Device does not support this property") when queried for
  `compact_daq_chassis_device`. Discovery now swallows the per-row
  failure and returns `None` for the optional `chassis` field.

## [0.2.0] - 2026-05-10

### Added

- Per-channel analog-input configuration:
  - `AnalogInputBase` shared parent for `AnalogInputVoltage` and
    `ThermocoupleInput`. Carries the per-channel knobs NI exposes only
    as channel properties on the object returned by
    `add_ai_*_chan(...)` — not as kwargs.
  - `adc_timing_mode` (`ADCTimingMode`) plus `adc_custom_timing_mode`
    for the `ADCTimingMode.CUSTOM` case. Trades conversion rate for
    resolution and configures line-frequency rejection on delta-sigma
    modules (NI 9213 / 9214, 9239, 4300-series). `__post_init__`
    rejects mismatched pairing — `CUSTOM` requires the integer code,
    and the integer code is only valid with `CUSTOM`.
  - `auto_zero_mode` (`AutoZeroType`) — `NONE` / `ONCE` /
    `EVERY_SAMPLE`. Controls per-channel auto-zero calibration on
    modules that support it.
  - `NidaqmxBackend._apply_ai_channel_attrs` writes both attributes as
    channel properties after `add_ai_*_chan` returns. Module-level
    support is detected at set time; unsupported attributes surface as
    `NIDaqBackendError` carrying NI's error code.
- `nidaqlib.constants` module re-exporting NI driver constants:
  `ADCTimingMode`, `AutoZeroType`, `CJCSource`, `LoggingMode`,
  `LoggingOperation`, `TemperatureUnits`, `TerminalConfiguration`,
  `ThermocoupleType`. All eight also re-exported at the top level so
  `from nidaqlib import ADCTimingMode` works.
- `docs/channels.md`: new "AI channel attributes", "ADC timing mode",
  and "Auto-zero mode" sections covering trade-offs, mode tables, and
  hardware-support caveats.
- Synchronization, counters, and metadata:
  - `TriggerSpec` hierarchy (design doc §8.1):
    `DigitalEdgeStartTrigger`, `AnalogEdgeStartTrigger`,
    `DigitalEdgeReferenceTrigger`. `TaskSpec.trigger` now accepts
    `TriggerSpec | None`. JSON `to_dict` / `from_dict` round-trip via a
    registry on the base class. `AnalogTriggerSlope` enum re-exported.
  - `NidaqmxBackend.configure_trigger` (NI ordering: timing first,
    trigger after) and `FakeDaqBackend.configure_trigger` for tests.
  - Counter-input channels: `CounterFrequencyInput`,
    `CounterPeriodInput`, `CounterEdgeCountInput`. Counter-output
    channels with safety metadata: `CounterPulseFrequency`,
    `CounterPulseTime`, `CounterPulseTicks`. Backend dispatch wired in
    `NidaqmxBackend.add_channel`.
  - `DaqManager.start_synchronized(master, slaves, ...)` for multi-task
    coordination — slaves armed sequentially before the master,
    automatic LIFO rollback if any slave fails to arm.
  - `RunMetadata` (design doc §18.2) with auto-detected library /
    driver / interpreter versions, JSON `to_dict` / `from_dict`, and
    sidecar helpers `write_sidecar` / `read_sidecar` /
    `sidecar_path_for` (design doc §18.4).
  - `docs/timing.md` filled in: sample-clock timing, triggers, and the
    `start_synchronized` recipe.
  - Example `examples/synchronized_acquisition.py` covering the
    master / slave pattern end-to-end.
- Outputs and manager:
  - Output / digital channel specs: `AnalogOutputVoltage` (with
    `safe_min` / `safe_max` / `requires_confirm` per design doc §17.3),
    `DigitalInput`, `DigitalOutput`.
  - `DaqSession.write(values, *, confirm=False)` with the §17 safety
    gate — refuses on missing/unknown keys, refuses without
    `confirm=True` whenever any target channel sets `requires_confirm`,
    and rejects (never silently clamps) AO values outside the resolved
    `safe_min` / `safe_max` window.
  - `DaqManager` and `DeviceResult` (design doc §15) — multi-task
    lifecycle with per-task locks, LIFO unwind, idempotent ref-counted
    `add` / `remove`, and `ExceptionGroup` semantics on group failures.
    Honours `ErrorPolicy.RAISE` / `ErrorPolicy.RETURN` for `start`,
    `stop`, `poll`, `read_block`.
  - Discovery-driven preflight in `DaqManager.add` raising
    `NIDaqResourceError` on obvious physical-channel overlap (best
    effort; NI is final authority).
  - `record_polled` accepts `DaqSession | DaqManager`; manager mode
    emits `Mapping[str, DeviceResult[DaqReading]]` per tick.
  - `PostgresSink` / `PostgresConfig` behind the `postgres` extra for
    row-oriented readings/samples plus block summary rows.
  - CLIs: `nidaq-read` (one-shot or streamed scalar), `nidaq-info`
    (driver / device / library report).
  - `docs/safety.md` rewritten with the tiered safety model, gate
    behaviour, and recommended patterns.
  - New error classes: `NIDaqWriteError`, `NIDaqResourceError`.
  - `NidaqmxBackend.write` (AO / DO via stream writers) and
    `add_channel` dispatch for AO / DI / DO. `FakeDaqBackend` mirrors
    write recording (`_FakeTask.writes` log) and scripted
    `write_errors`.
- Repository scaffold: `pyproject.toml`, `pre-commit`, GitHub
  Actions CI / docs / release workflows, `zensical` docs site, `uv` dependency
  groups, `ruff` / `mypy` / `pyright` configuration, `pytest` with AnyIO
  cross-backend fixture, and stub modules per design doc §6.
- `_logging.py` and `_runtime.py` ported from the sibling
  `alicatlib` / `sartoriuslib` packages.
- Design document (`docs/design.md`).

### Changed

- CLIs (`nidaq-read`, `nidaq-capture`) and the test suite now import NI
  driver constants from `nidaqlib.constants` rather than reaching
  through to `nidaqmx.constants` directly. The members are the same
  enum objects — `nidaqlib` does not re-shape them.

### Fixed

- `AnalogInputVoltage.terminal_config` is now serialised via the
  enum's `.value` int and restored on `from_dict`. Prior versions
  stored the enum object as-is, breaking JSON round-trip whenever
  `terminal_config` was set.

[0.3.1]: https://github.com/GraysonBellamy/nidaqlib/releases/tag/v0.3.1
[0.3.0]: https://github.com/GraysonBellamy/nidaqlib/releases/tag/v0.3.0
[0.2.0]: https://github.com/GraysonBellamy/nidaqlib/releases/tag/v0.2.0
[0.1.0]: https://github.com/GraysonBellamy/nidaqlib/releases/tag/v0.1.0
