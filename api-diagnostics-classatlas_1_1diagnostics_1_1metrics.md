# atlas::diagnostics::metrics

[Library index](library-diagnostics)

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/diagnostics/include/atlas/diagnostics/metrics.hpp#L108)

Explicit thread-safe counter/gauge registry; no sampling or telemetry transport starts automatically.

No metrics are sampled or transmitted automatically. Snapshots are cumulative and owning; adapters must not treat each report as a fresh counter increment. Stop callers before destruction.

## Public Func

<a name="classatlas_1_1diagnostics_1_1metrics_1a72e808b9699a71acc4d75555e54033a0"></a>

### `metrics`

```cpp
atlas::diagnostics::metrics::metrics(metrics_options options={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/diagnostics/include/atlas/diagnostics/metrics.hpp#L115)

Create an empty bounded numeric registry; observations and reporting are explicit caller operations.

- **options**: Explicit validated configuration/policy for this instance.

<a name="classatlas_1_1diagnostics_1_1metrics_1a831abe0250b71329770f9e0f06ed9971"></a>

### `~metrics`

```cpp
atlas::diagnostics::metrics::~metrics()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/diagnostics/include/atlas/diagnostics/metrics.hpp#L117)

Release metrics resources and complete its scoped cleanup.

<a name="classatlas_1_1diagnostics_1_1metrics_1a9bf225736e977cfaf804d6d6407abe82"></a>

### `metrics`

```cpp
atlas::diagnostics::metrics::metrics(const metrics &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/diagnostics/include/atlas/diagnostics/metrics.hpp#L120)

Create an empty bounded numeric registry; observations and reporting are explicit caller operations.

<a name="classatlas_1_1diagnostics_1_1metrics_1a957fba1bcd632a018f27aa684e34a195"></a>

### `operator=`

```cpp
metrics & atlas::diagnostics::metrics::operator=(const metrics &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/diagnostics/include/atlas/diagnostics/metrics.hpp#L122)

Disable copy construction/assignment to preserve unique lifecycle ownership.

<a name="classatlas_1_1diagnostics_1_1metrics_1a8f3b5c91453d6f7909e9c10680dee6e4"></a>

### `increment`

```cpp
bool atlas::diagnostics::metrics::increment(std::string_view name, double amount=1, const metric_attributes &attributes={}) noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/diagnostics/include/atlas/diagnostics/metrics.hpp#L124)

Counter increments must be finite and nonnegative; gauges accept finite values.

<a name="classatlas_1_1diagnostics_1_1metrics_1aafd1b6e0e51748215f7db7627aea88e1"></a>

### `set`

```cpp
bool atlas::diagnostics::metrics::set(std::string_view name, double value, const metric_attributes &attributes={}) noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/diagnostics/include/atlas/diagnostics/metrics.hpp#L132)

Replace a gauge with a finite value while preserving stable instrument kind per name.

- **name**: Case-sensitive diagnostic or metric name; metric names must be nonempty bounded UTF-8.

- **value**: Finite numeric observation; gauges accept negative values.

- **attributes**: Owned copies of bounded dimension pairs; duplicate keys are rejected.

<a name="classatlas_1_1diagnostics_1_1metrics_1a8e0d1c22f4670483029a59033eeb3ecb"></a>

### `snapshot`

```cpp
metric_snapshot atlas::diagnostics::metrics::snapshot() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/diagnostics/include/atlas/diagnostics/metrics.hpp#L135)

Owning, cumulative snapshot; may throw on allocation failure. Does not reset values.

<a name="classatlas_1_1diagnostics_1_1metrics_1a6e8b0bb2f20d2bceb8895640e50c747c"></a>

### `statistics`

```cpp
metrics_statistics atlas::diagnostics::metrics::statistics() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/diagnostics/include/atlas/diagnostics/metrics.hpp#L137)

Return an observational snapshot of this instance's counters without resetting them.

<a name="classatlas_1_1diagnostics_1_1metrics_1ac0994ec894e4d132a00da83f41c9270c"></a>

### `report`

```cpp
bool atlas::diagnostics::metrics::report(metrics_output &output) noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/diagnostics/include/atlas/diagnostics/metrics.hpp#L139)

Synchronous explicit delivery outside collection locks, on the calling thread.

