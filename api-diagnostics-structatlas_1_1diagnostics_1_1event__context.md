# atlas::diagnostics::event_context

[Library index](library-diagnostics)

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/diagnostics/include/atlas/diagnostics/profiling.hpp#L48)

Optional task correlation and timing metadata copied into recorded events.

## Public Attrib

<a name="structatlas_1_1diagnostics_1_1event__context_1ac8fbd1692da85be631c0578de8312f86"></a>

### `id`

```cpp
std::uint64_t atlas::diagnostics::event_context::id {0}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/diagnostics/include/atlas/diagnostics/profiling.hpp#L51)

Optional runtime-local task identity copied into the event.

<a name="structatlas_1_1diagnostics_1_1event__context_1afde31f4aae321db736369c1ff486ae10"></a>

### `parent_id`

```cpp
std::uint64_t atlas::diagnostics::event_context::parent_id {0}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/diagnostics/include/atlas/diagnostics/profiling.hpp#L53)

Optional parent identity; zero denotes an independent or uncorrelated event.

<a name="structatlas_1_1diagnostics_1_1event__context_1aa8d4524f9b569c22749ba289e44666ea"></a>

### `result`

```cpp
std::string_view atlas::diagnostics::event_context::result
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/diagnostics/include/atlas/diagnostics/profiling.hpp#L55)

Borrowed outcome text copied during event capture.

<a name="structatlas_1_1diagnostics_1_1event__context_1afeb803b99158cd0c430352d69a2f63dc"></a>

### `priority`

```cpp
std::uint32_t atlas::diagnostics::event_context::priority {0}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/diagnostics/include/atlas/diagnostics/profiling.hpp#L57)

Numeric scheduling class exported as event metadata.

<a name="structatlas_1_1diagnostics_1_1event__context_1a20c68dcdb562e56b3296c878294c0d7f"></a>

### `dependency_wait`

```cpp
std::chrono::nanoseconds atlas::diagnostics::event_context::dependency_wait {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/diagnostics/include/atlas/diagnostics/profiling.hpp#L59)

Time spent waiting for dependencies.

<a name="structatlas_1_1diagnostics_1_1event__context_1ae97cf68f6dc93ddd8d5614db00b0d278"></a>

### `queue_wait`

```cpp
std::chrono::nanoseconds atlas::diagnostics::event_context::queue_wait {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/diagnostics/include/atlas/diagnostics/profiling.hpp#L61)

Time spent in the ready queue.

<a name="structatlas_1_1diagnostics_1_1event__context_1a88d812f1b66a566e105b1860d193bafe"></a>

### `join`

```cpp
std::chrono::nanoseconds atlas::diagnostics::event_context::join {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/diagnostics/include/atlas/diagnostics/profiling.hpp#L63)

Time spent joining child work.

<a name="structatlas_1_1diagnostics_1_1event__context_1ad40b8ce4d3cff53ba9250feb31d88567"></a>

### `total`

```cpp
std::chrono::nanoseconds atlas::diagnostics::event_context::total {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/diagnostics/include/atlas/diagnostics/profiling.hpp#L65)

Total elapsed task lifetime.

<a name="structatlas_1_1diagnostics_1_1event__context_1a452cd8b766c3f66a54ba579c3fc2cdc5"></a>

### `origin`

```cpp
std::string_view atlas::diagnostics::event_context::origin {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/diagnostics/include/atlas/diagnostics/profiling.hpp#L67)

Optional borrowed producer provenance copied into the capture's string budget.

<a name="structatlas_1_1diagnostics_1_1event__context_1a4e143a7cdf862d5312161f2346ed9a35"></a>

### `device_track`

```cpp
std::uint64_t atlas::diagnostics::event_context::device_track {0}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/diagnostics/include/atlas/diagnostics/profiling.hpp#L69)

Nonzero device queue identity uses a separate device track; zero selects CPU thread.

