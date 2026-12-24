# atlas::diagnostics::operation_scope

[Library index](library-diagnostics)

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/diagnostics/include/atlas/diagnostics/instrumentation.hpp#L12)

Observe unwinding in legacy callers. Checked callers use [operation_measurement](api-diagnostics-classatlas_1_1diagnostics_1_1operation__measurement) directly.

## Public Func

<a name="classatlas_1_1diagnostics_1_1operation__scope_1ad87d60fa60b943f887a7a5ab066457f4"></a>

### `operation_scope`

```cpp
atlas::diagnostics::operation_scope::operation_scope(const services &destinations, operation_label label, event_context context={}) noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/diagnostics/include/atlas/diagnostics/instrumentation.hpp#L16)

Destinations and label storage must outlive the measured operation.

<a name="classatlas_1_1diagnostics_1_1operation__scope_1ae789989a87c872d5d5182b021cc9c360"></a>

### `~operation_scope`

```cpp
atlas::diagnostics::operation_scope::~operation_scope()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/diagnostics/include/atlas/diagnostics/instrumentation.hpp#L35)

Report only failures originating inside this scope.

<a name="classatlas_1_1diagnostics_1_1operation__scope_1ae0cecbf05901ce4e82b94e5fa790430d"></a>

### `operation_scope`

```cpp
atlas::diagnostics::operation_scope::operation_scope(const operation_scope &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/diagnostics/include/atlas/diagnostics/instrumentation.hpp#L48)

One scope emits at most one interval.

<a name="classatlas_1_1diagnostics_1_1operation__scope_1a1a347c94aef2dde27f0e53928192b1d9"></a>

### `operator=`

```cpp
operation_scope & atlas::diagnostics::operation_scope::operator=(const operation_scope &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/diagnostics/include/atlas/diagnostics/instrumentation.hpp#L49)

Scope ownership is unique.

