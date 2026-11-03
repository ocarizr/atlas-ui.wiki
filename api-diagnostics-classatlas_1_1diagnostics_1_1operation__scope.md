# atlas::diagnostics::operation_scope

[Library index](library-diagnostics)

[Source](https://github.com/ocarizr/atlas-ui/blob/801c6e5833015b6fc776b0da58775568d18abeeb/libs/diagnostics/include/atlas/diagnostics/instrumentation.hpp#L50)

Borrow stable labels and destinations for one CPU interval; no file or global capture.

## Public Func

<a name="classatlas_1_1diagnostics_1_1operation__scope_1a9063d9cbf516a0f932975ac54eb3088d"></a>

### `operation_scope`

```cpp
atlas::diagnostics::operation_scope::operation_scope(const services &destinations, operation_label label) noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/801c6e5833015b6fc776b0da58775568d18abeeb/libs/diagnostics/include/atlas/diagnostics/instrumentation.hpp#L54)

Destinations and label storage must outlive the measured operation.

<a name="classatlas_1_1diagnostics_1_1operation__scope_1ae789989a87c872d5d5182b021cc9c360"></a>

### `~operation_scope`

```cpp
atlas::diagnostics::operation_scope::~operation_scope()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/801c6e5833015b6fc776b0da58775568d18abeeb/libs/diagnostics/include/atlas/diagnostics/instrumentation.hpp#L72)

Record CPU wall duration and exception unwinding only when probes are compiled in.

<a name="classatlas_1_1diagnostics_1_1operation__scope_1ae0cecbf05901ce4e82b94e5fa790430d"></a>

### `operation_scope`

```cpp
atlas::diagnostics::operation_scope::operation_scope(const operation_scope &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/801c6e5833015b6fc776b0da58775568d18abeeb/libs/diagnostics/include/atlas/diagnostics/instrumentation.hpp#L90)

One scope emits at most one interval.

<a name="classatlas_1_1diagnostics_1_1operation__scope_1a1a347c94aef2dde27f0e53928192b1d9"></a>

### `operator=`

```cpp
operation_scope & atlas::diagnostics::operation_scope::operator=(const operation_scope &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/801c6e5833015b6fc776b0da58775568d18abeeb/libs/diagnostics/include/atlas/diagnostics/instrumentation.hpp#L91)

Scope ownership is unique.

