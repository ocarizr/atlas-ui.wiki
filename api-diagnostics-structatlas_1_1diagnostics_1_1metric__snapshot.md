# atlas::diagnostics::metric_snapshot

[Library index](library-diagnostics)

[Source](https://github.com/ocarizr/atlas-ui/blob/2a63e3965b84dbcd2c850a4f90120e6f6d9abbb3/libs/diagnostics/include/atlas/diagnostics/metrics.hpp#L59)

Owning cumulative series view with wall-clock start/capture timestamps, not a replay record.

## Public Attrib

<a name="structatlas_1_1diagnostics_1_1metric__snapshot_1afe7fbef8711527522110cdc0d897c5a0"></a>

### `started`

```cpp
std::chrono::system_clock::time_point atlas::diagnostics::metric_snapshot::started {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2a63e3965b84dbcd2c850a4f90120e6f6d9abbb3/libs/diagnostics/include/atlas/diagnostics/metrics.hpp#L62)

Wall-clock registry creation time; clock adjustments may move it backward.

<a name="structatlas_1_1diagnostics_1_1metric__snapshot_1a560476523f72d290e493805abb580daa"></a>

### `captured`

```cpp
std::chrono::system_clock::time_point atlas::diagnostics::metric_snapshot::captured {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2a63e3965b84dbcd2c850a4f90120e6f6d9abbb3/libs/diagnostics/include/atlas/diagnostics/metrics.hpp#L64)

Wall-clock snapshot capture time; clock adjustments may move it backward.

<a name="structatlas_1_1diagnostics_1_1metric__snapshot_1a3a538f9a50fd64cf37b44d49a0e33d2f"></a>

### `points`

```cpp
std::vector<metric_point> atlas::diagnostics::metric_snapshot::points
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2a63e3965b84dbcd2c850a4f90120e6f6d9abbb3/libs/diagnostics/include/atlas/diagnostics/metrics.hpp#L66)

Owned cumulative counter/gauge observations sorted by name and dimensions.

