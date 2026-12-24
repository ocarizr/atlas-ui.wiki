# atlas::diagnostics::operation_measurement

[Library index](library-diagnostics)

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/diagnostics/include/atlas/diagnostics/services.hpp#L49)

Measure one operation. Report a checked failure before leaving the scope.

## Public Func

<a name="classatlas_1_1diagnostics_1_1operation__measurement_1a69e85947b0d006918a02b180a848a01f"></a>

### `operation_measurement`

```cpp
atlas::diagnostics::operation_measurement::operation_measurement(const services &destinations, operation_label label, event_context context={}) noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/diagnostics/include/atlas/diagnostics/services.hpp#L53)

Borrow the destinations, label storage and event metadata until destruction.

<a name="classatlas_1_1diagnostics_1_1operation__measurement_1a99bda40b7ed10ad61c8588d69e3eb818"></a>

### `fail`

```cpp
void atlas::diagnostics::operation_measurement::fail() noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/diagnostics/include/atlas/diagnostics/services.hpp#L66)

Mark the operation as failed. Multiple reports produce one observation.

<a name="classatlas_1_1diagnostics_1_1operation__measurement_1a34674b7d2b2092e426425103f0dc4c66"></a>

### `observed`

```cpp
bool atlas::diagnostics::operation_measurement::observed() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/diagnostics/include/atlas/diagnostics/services.hpp#L72)

Avoid measuring an inactive legacy scope.

<a name="classatlas_1_1diagnostics_1_1operation__measurement_1a2c256e502d7af1d612f919694f17cfd9"></a>

### `~operation_measurement`

```cpp
atlas::diagnostics::operation_measurement::~operation_measurement()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/diagnostics/include/atlas/diagnostics/services.hpp#L79)

Publish the final outcome independently to each enabled destination.

<a name="classatlas_1_1diagnostics_1_1operation__measurement_1a7145ebe6581c2e08e8dfd463defdf426"></a>

### `operation_measurement`

```cpp
atlas::diagnostics::operation_measurement::operation_measurement(const operation_measurement &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/diagnostics/include/atlas/diagnostics/services.hpp#L96)

Unique observation.

<a name="classatlas_1_1diagnostics_1_1operation__measurement_1af4641fece778c0a041ddc3f0468303f6"></a>

### `operator=`

```cpp
operation_measurement & atlas::diagnostics::operation_measurement::operator=(const operation_measurement &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/diagnostics/include/atlas/diagnostics/services.hpp#L97)

No reassignment.

