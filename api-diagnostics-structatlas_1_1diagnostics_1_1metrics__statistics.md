# atlas::diagnostics::metrics_statistics

[Library index](library-diagnostics)

[Source](https://github.com/ocarizr/atlas-ui/blob/310f09f6c0123609eb45395db8af72ad50ff838e/libs/diagnostics/include/atlas/diagnostics/metrics.hpp#L70)

Observational metric admission, rejection, cardinality-loss and export counts.

## Public Attrib

<a name="structatlas_1_1diagnostics_1_1metrics__statistics_1a31f3f1850a414235c87e69149c202229"></a>

### `series`

```cpp
std::size_t atlas::diagnostics::metrics_statistics::series {0}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/310f09f6c0123609eb45395db8af72ad50ff838e/libs/diagnostics/include/atlas/diagnostics/metrics.hpp#L73)

Current number of retained metric name/dimension combinations.

<a name="structatlas_1_1diagnostics_1_1metrics__statistics_1ae7ae09a6f298acd5c49e7ccc138ec8bc"></a>

### `accepted`

```cpp
std::uint64_t atlas::diagnostics::metrics_statistics::accepted {0}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/310f09f6c0123609eb45395db8af72ad50ff838e/libs/diagnostics/include/atlas/diagnostics/metrics.hpp#L75)

Total successfully applied observations.

<a name="structatlas_1_1diagnostics_1_1metrics__statistics_1a3e7ab866e8313c5cb4e915e69cf2cf39"></a>

### `rejected`

```cpp
std::uint64_t atlas::diagnostics::metrics_statistics::rejected {0}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/310f09f6c0123609eb45395db8af72ad50ff838e/libs/diagnostics/include/atlas/diagnostics/metrics.hpp#L77)

Total rejected invalid observations.

<a name="structatlas_1_1diagnostics_1_1metrics__statistics_1a9dc90254b01b21cbb083cff7adb66a84"></a>

### `dropped`

```cpp
std::uint64_t atlas::diagnostics::metrics_statistics::dropped {0}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/310f09f6c0123609eb45395db8af72ad50ff838e/libs/diagnostics/include/atlas/diagnostics/metrics.hpp#L79)

Total observations dropped due to capacity limits.

<a name="structatlas_1_1diagnostics_1_1metrics__statistics_1a3015380e15be0322637a15998efa7be3"></a>

### `exported`

```cpp
std::uint64_t atlas::diagnostics::metrics_statistics::exported {0}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/310f09f6c0123609eb45395db8af72ad50ff838e/libs/diagnostics/include/atlas/diagnostics/metrics.hpp#L81)

Total successful snapshot reports.

<a name="structatlas_1_1diagnostics_1_1metrics__statistics_1a2ba9461aeab492cc89a71489f9f81818"></a>

### `export_errors`

```cpp
std::uint64_t atlas::diagnostics::metrics_statistics::export_errors {0}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/310f09f6c0123609eb45395db8af72ad50ff838e/libs/diagnostics/include/atlas/diagnostics/metrics.hpp#L83)

Total failed snapshot reports.

