# atlas::diagnostics::metric_point

[Library index](library-diagnostics)

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/diagnostics/include/atlas/diagnostics/metrics.hpp#L45)

One owned numeric series identified by name and canonical key/value dimensions.

## Public Attrib

<a name="structatlas_1_1diagnostics_1_1metric__point_1aaf5140be9fdcc8c56e8a418f24b0f8b4"></a>

### `name`

```cpp
std::string atlas::diagnostics::metric_point::name
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/diagnostics/include/atlas/diagnostics/metrics.hpp#L48)

Owned case-sensitive instrument name identifying this metric family.

<a name="structatlas_1_1diagnostics_1_1metric__point_1ae9b72ce0bb23f613361fe5f1bc6f42ae"></a>

### `attributes`

```cpp
metric_attributes atlas::diagnostics::metric_point::attributes
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/diagnostics/include/atlas/diagnostics/metrics.hpp#L50)

Owned key/value metric dimensions sorted canonically in snapshots.

<a name="structatlas_1_1diagnostics_1_1metric__point_1aa490a411e8074f82c85dbd47e03ca065"></a>

### `kind`

```cpp
metric_kind atlas::diagnostics::metric_point::kind {metric_kind::counter}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/diagnostics/include/atlas/diagnostics/metrics.hpp#L52)

Counter or gauge aggregation policy, fixed per name within one registry.

<a name="structatlas_1_1diagnostics_1_1metric__point_1abefcd03e531df49d781d1ecfcbb90c96"></a>

### `value`

```cpp
double atlas::diagnostics::metric_point::value {0}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/diagnostics/include/atlas/diagnostics/metrics.hpp#L54)

Cumulative counter total or last accepted finite gauge observation.

