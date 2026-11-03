# atlas::diagnostics::diagnostics_settings

[Library index](library-diagnostics)

[Source](https://github.com/ocarizr/atlas-ui/blob/439078cf7ee38f5eef9d550efa79d24ab9235da5/libs/diagnostics/include/atlas/diagnostics/settings.hpp#L15)

Parsed logging/profiling/metrics options; parsing does not construct collectors or open storage.

## Public Attrib

<a name="structatlas_1_1diagnostics_1_1diagnostics__settings_1a6e44dc28285fdc6a76d1041a656ef5f3"></a>

### `logging`

```cpp
logging_options atlas::diagnostics::diagnostics_settings::logging
```

[Source](https://github.com/ocarizr/atlas-ui/blob/439078cf7ee38f5eef9d550efa79d24ab9235da5/libs/diagnostics/include/atlas/diagnostics/settings.hpp#L18)

Parsed structured logging options; parsing alone creates no backend.

<a name="structatlas_1_1diagnostics_1_1diagnostics__settings_1a2e6f7716164b0a3c0f51e8da28c0375a"></a>

### `profiling`

```cpp
profiling_options atlas::diagnostics::diagnostics_settings::profiling
```

[Source](https://github.com/ocarizr/atlas-ui/blob/439078cf7ee38f5eef9d550efa79d24ab9235da5/libs/diagnostics/include/atlas/diagnostics/settings.hpp#L20)

Parsed bounded profiling options; parsing alone starts no capture.

<a name="structatlas_1_1diagnostics_1_1diagnostics__settings_1a7a3751a4d3438bba1e9afa5c9ca3eecd"></a>

### `metrics`

```cpp
metrics_options atlas::diagnostics::diagnostics_settings::metrics
```

[Source](https://github.com/ocarizr/atlas-ui/blob/439078cf7ee38f5eef9d550efa79d24ab9235da5/libs/diagnostics/include/atlas/diagnostics/settings.hpp#L22)

Parsed bounded metrics options; parsing alone records no observations.

