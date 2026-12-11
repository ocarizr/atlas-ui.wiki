# atlas::diagnostics::metrics_output

[Library index](library-diagnostics)

[Source](https://github.com/ocarizr/atlas-ui/blob/74a4bd9c6b2c8b2f97e9fdaac7795478f94f6b29/libs/diagnostics/include/atlas/diagnostics/metrics.hpp#L87)

Implement transport/platform mapping here. No output is installed automatically.

## Public Func

<a name="classatlas_1_1diagnostics_1_1metrics__output_1aff6a01b9827cd9bae7d34833a235525c"></a>

### `~metrics_output`

```cpp
virtual atlas::diagnostics::metrics_output::~metrics_output()=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/74a4bd9c6b2c8b2f97e9fdaac7795478f94f6b29/libs/diagnostics/include/atlas/diagnostics/metrics.hpp#L91)

Release metrics output resources and complete its scoped cleanup.

<a name="classatlas_1_1diagnostics_1_1metrics__output_1abcfa4338b878d07dec2ae34d3e3d7e6f"></a>

### `publish`

```cpp
virtual void atlas::diagnostics::metrics_output::publish(const metric_snapshot &snapshot)=0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/74a4bd9c6b2c8b2f97e9fdaac7795478f94f6b29/libs/diagnostics/include/atlas/diagnostics/metrics.hpp#L94)

Accept a call-scoped cumulative snapshot; asynchronous adapters must retain their own owning copy.

