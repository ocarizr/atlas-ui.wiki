# atlas::diagnostics::emergency_log

[Library index](library-diagnostics)

[Source](https://github.com/ocarizr/atlas-ui/blob/e645b366565e5da2d874fe644269752527de69f0/libs/diagnostics/include/atlas/diagnostics/emergency.hpp#L40)

Concurrent best-effort admission. Caller-provided storage is exclusively borrowed until all operations finish. Drain explicitly before destruction.

## Public Func

<a name="classatlas_1_1diagnostics_1_1emergency__log_1af4fb0de8f7f8ecd31d05983ca26def98"></a>

### `emergency_log`

```cpp
atlas::diagnostics::emergency_log::emergency_log(std::span< memory_failure > records={}) noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e645b366565e5da2d874fe644269752527de69f0/libs/diagnostics/include/atlas/diagnostics/emergency.hpp#L51)

Bind fixed storage without creating a backend.

<a name="classatlas_1_1diagnostics_1_1emergency__log_1a05fac5e4813fb454edc323e2a80fa5bd"></a>

### `report`

```cpp
bool atlas::diagnostics::emergency_log::report(memory_failure failure) noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e645b366565e5da2d874fe644269752527de69f0/libs/diagnostics/include/atlas/diagnostics/emergency.hpp#L56)

Attempt one bounded copy without invoking an output, formatter or allocator.

<a name="classatlas_1_1diagnostics_1_1emergency__log_1a212cda98d7ac673295804d550a3001d3"></a>

### `drain`

```cpp
bool atlas::diagnostics::emergency_log::drain(emergency_output &output) noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e645b366565e5da2d874fe644269752527de69f0/libs/diagnostics/include/atlas/diagnostics/emergency.hpp#L80)

Retire a batch in admission order. Return false on contention or any output failure. New reports during drain are dropped, including those from the output itself.

<a name="classatlas_1_1diagnostics_1_1emergency__log_1a167fe552e97e58822bd6a092d8ed2834"></a>

### `shutdown`

```cpp
void atlas::diagnostics::emergency_log::shutdown() noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e645b366565e5da2d874fe644269752527de69f0/libs/diagnostics/include/atlas/diagnostics/emergency.hpp#L103)

Close admission. Join producers before the final drain and destruction.

<a name="classatlas_1_1diagnostics_1_1emergency__log_1a8258915a62fc0636a5e61594bcc5b8e4"></a>

### `statistics`

```cpp
emergency_statistics atlas::diagnostics::emergency_log::statistics() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e645b366565e5da2d874fe644269752527de69f0/libs/diagnostics/include/atlas/diagnostics/emergency.hpp#L109)

Observe loss without acquiring the output guard.

