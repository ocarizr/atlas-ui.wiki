# atlas::diagnostics

[Library index](library-diagnostics)

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/diagnostics/include/atlas/diagnostics/emergency.hpp#L11)



- [atlas::diagnostics::diagnostics_settings](api-diagnostics-structatlas_1_1diagnostics_1_1diagnostics__settings)

- [atlas::diagnostics::emergency_log](api-diagnostics-classatlas_1_1diagnostics_1_1emergency__log)

- [atlas::diagnostics::emergency_output](api-diagnostics-classatlas_1_1diagnostics_1_1emergency__output)

- [atlas::diagnostics::emergency_statistics](api-diagnostics-structatlas_1_1diagnostics_1_1emergency__statistics)

- [atlas::diagnostics::event_context](api-diagnostics-structatlas_1_1diagnostics_1_1event__context)

- [atlas::diagnostics::log_output](api-diagnostics-classatlas_1_1diagnostics_1_1log__output)

- [atlas::diagnostics::log_record](api-diagnostics-structatlas_1_1diagnostics_1_1log__record)

- [atlas::diagnostics::log_statistics](api-diagnostics-structatlas_1_1diagnostics_1_1log__statistics)

- [atlas::diagnostics::logger](api-diagnostics-classatlas_1_1diagnostics_1_1logger)

- [atlas::diagnostics::logging_options](api-diagnostics-structatlas_1_1diagnostics_1_1logging__options)

- [atlas::diagnostics::memory_failure](api-diagnostics-structatlas_1_1diagnostics_1_1memory__failure)

- [atlas::diagnostics::metric_point](api-diagnostics-structatlas_1_1diagnostics_1_1metric__point)

- [atlas::diagnostics::metric_snapshot](api-diagnostics-structatlas_1_1diagnostics_1_1metric__snapshot)

- [atlas::diagnostics::metrics](api-diagnostics-classatlas_1_1diagnostics_1_1metrics)

- [atlas::diagnostics::metrics_options](api-diagnostics-structatlas_1_1diagnostics_1_1metrics__options)

- [atlas::diagnostics::metrics_output](api-diagnostics-classatlas_1_1diagnostics_1_1metrics__output)

- [atlas::diagnostics::metrics_statistics](api-diagnostics-structatlas_1_1diagnostics_1_1metrics__statistics)

- [atlas::diagnostics::operation_label](api-diagnostics-structatlas_1_1diagnostics_1_1operation__label)

- [atlas::diagnostics::operation_measurement](api-diagnostics-classatlas_1_1diagnostics_1_1operation__measurement)

- [atlas::diagnostics::operation_scope](api-diagnostics-classatlas_1_1diagnostics_1_1operation__scope)

- [atlas::diagnostics::profile_scope](api-diagnostics-classatlas_1_1diagnostics_1_1profile__scope)

- [atlas::diagnostics::profile_statistics](api-diagnostics-structatlas_1_1diagnostics_1_1profile__statistics)

- [atlas::diagnostics::profiler](api-diagnostics-classatlas_1_1diagnostics_1_1profiler)

- [atlas::diagnostics::profiling_options](api-diagnostics-structatlas_1_1diagnostics_1_1profiling__options)

- [atlas::diagnostics::services](api-diagnostics-structatlas_1_1diagnostics_1_1services)

## Enum

<a name="logging_8hpp_1ad8859ea51b0c37d20fefcd5b1c1ff649"></a>

### `log_level`

```cpp
log_level
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/diagnostics/include/atlas/diagnostics/logging.hpp#L20)

Structured logging severity ordered from trace through disabled output.

<a name="logging_8hpp_1ad8859ea51b0c37d20fefcd5b1c1ff649a04a75036e9d520bb983c5ed03b8d0182"></a>

#### `trace`

Most verbose structured logging level.

<a name="logging_8hpp_1ad8859ea51b0c37d20fefcd5b1c1ff649aad42f6697b035b7580e4fef93be20b4d"></a>

#### `debug`

Detailed diagnostic logging below the default information threshold.

<a name="logging_8hpp_1ad8859ea51b0c37d20fefcd5b1c1ff649acaf9b6b99962bf5c2264824231d7a40c"></a>

#### `info`

Ordinary operational logging severity.

<a name="logging_8hpp_1ad8859ea51b0c37d20fefcd5b1c1ff649a7b83d3f08fa392b79e3f553b585971cd"></a>

#### `warning`

Operational warning severity above ordinary informational messages.

<a name="logging_8hpp_1ad8859ea51b0c37d20fefcd5b1c1ff649acb5e100e5a9a3e7f6d1fd97512215282"></a>

#### `error`

Operational error severity below critical failures.

<a name="logging_8hpp_1ad8859ea51b0c37d20fefcd5b1c1ff649a7e85bcb66fb9a809d5ab4f62a8b8bea8"></a>

#### `critical`

Highest enabled logging severity for severe failures.

<a name="logging_8hpp_1ad8859ea51b0c37d20fefcd5b1c1ff649a3262d48df5d75e3452f0f16b313b7808"></a>

#### `off`

Disable output for the matching category or logger.

<a name="metrics_8hpp_1a3d38bf9433f57801f9878573cdb2564f"></a>

### `metric_kind`

```cpp
metric_kind
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/diagnostics/include/atlas/diagnostics/metrics.hpp#L20)

Cumulative counter versus last-value gauge aggregation policy.

<a name="metrics_8hpp_1a3d38bf9433f57801f9878573cdb2564fa886bb73b3156b0aa24aac99d2de0b238"></a>

#### `counter`

Cumulative sum of finite nonnegative increments.

<a name="metrics_8hpp_1a3d38bf9433f57801f9878573cdb2564fa37e1a9c3ba6042b79266687d13f3c5ff"></a>

#### `gauge`

Most recently accepted finite numeric value for a metric series.

<a name="profiling_8hpp_1ad68e7cedf4b7f82c106f047bc133427b"></a>

### `flow_phase`

```cpp
flow_phase
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/diagnostics/include/atlas/diagnostics/profiling.hpp#L73)

Source and destination endpoints of a namespaced causal connection.

<a name="profiling_8hpp_1ad68e7cedf4b7f82c106f047bc133427ba8d589afa4dfaeeed85fff5aa78e5ff6a"></a>

#### `begin`

Source endpoint of a causal connection.

<a name="profiling_8hpp_1ad68e7cedf4b7f82c106f047bc133427ba7f021a1415b86f2d013b2618fb31ae53"></a>

#### `end`

Destination endpoint, bound to its enclosing duration.

## Typedef

<a name="metrics_8hpp_1a435f14e23df6e58165171bf3e1abad24"></a>

### `metric_attributes`

```cpp
using atlas::diagnostics::metric_attributes = std::vector<std::pair<std::string, std::string>>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/diagnostics/include/atlas/diagnostics/metrics.hpp#L28)

Owned key/value dimensions; order is canonicalized before identifying a metric series.

## Var

<a name="services_8hpp_1a1f73f341c94cd451929960387f9dbb38"></a>

### `instrumentation_enabled`

```cpp
bool atlas::diagnostics::instrumentation_enabled = ATLAS_PROFILING_ENABLED != 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/diagnostics/include/atlas/diagnostics/services.hpp#L22)

Whether library profiling probes are compiled for this configuration.

## Func

<a name="logging_8hpp_1a9f260087939555db1f2c6d0d2c5b97ac"></a>

### `validate`

```cpp
void atlas::diagnostics::validate(const logging_options &options)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/diagnostics/include/atlas/diagnostics/logging.hpp#L134)

Reject invalid configuration, handles or descriptors before mutating execution state.

- **options**: Explicit validated configuration/policy for this instance.

<a name="metrics_8hpp_1a94ce1267516eb7880042826350d730c0"></a>

### `validate`

```cpp
void atlas::diagnostics::validate(const metrics_options &options)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/diagnostics/include/atlas/diagnostics/metrics.hpp#L100)

Reject invalid configuration, handles or descriptors before mutating execution state.

- **options**: Explicit validated configuration/policy for this instance.

<a name="profiling_8hpp_1ab0253a2a88c8db7a3c99462353532097"></a>

### `validate`

```cpp
void atlas::diagnostics::validate(const profiling_options &options)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/diagnostics/include/atlas/diagnostics/profiling.hpp#L82)

Require positive event/string budgets and process identity.

- **options**: Explicit validated configuration/policy for this instance.

<a name="services_8hpp_1a8442d821a94d0417296da9a5a4ab2780"></a>

### `write`

```cpp
void atlas::diagnostics::write(const services &destinations, log_level level, std::string_view category, std::string_view message) noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/diagnostics/include/atlas/diagnostics/services.hpp#L32)

Record lifecycle/failure messages without changing library outcomes.

<a name="settings_8hpp_1ae11c5c7e7e5452773eb0edf23b4b8e93"></a>

### `parse_settings`

```cpp
diagnostics_settings atlas::diagnostics::parse_settings(std::string_view yaml)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/diagnostics/include/atlas/diagnostics/settings.hpp#L29)

Parse already-loaded YAML, rejecting unknown/duplicate keys and invalid options; never open files.

- **yaml**: Already-loaded YAML bytes; this function never opens a file.

