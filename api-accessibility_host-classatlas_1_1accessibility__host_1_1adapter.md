# atlas::accessibility_host::adapter

[Library index](library-accessibility_host)

[Source](https://github.com/ocarizr/atlas-ui/blob/9ec831dc7a65bc0aa1492f55eb171f81f09bec89/libs/accessibility_host/include/atlas/accessibility_host/adapter.hpp#L22)

Window owner attachment; destroy before its borrowed window and close its channel first.

## Public Func

<a name="classatlas_1_1accessibility__host_1_1adapter_1a4fac7d599bb6c048ed550e63b863812e"></a>

### `adapter`

```cpp
atlas::accessibility_host::adapter::adapter(window::window &window, std::shared_ptr< accessibility::channel > source, diagnostics::services sinks={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9ec831dc7a65bc0aa1492f55eb171f81f09bec89/libs/accessibility_host/include/atlas/accessibility_host/adapter.hpp#L25)

Attach without exposing SDK types.

<a name="classatlas_1_1accessibility__host_1_1adapter_1aef60dea0ac884ddd7f6e8002c1ed6019"></a>

### `~adapter`

```cpp
atlas::accessibility_host::adapter::~adapter()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9ec831dc7a65bc0aa1492f55eb171f81f09bec89/libs/accessibility_host/include/atlas/accessibility_host/adapter.hpp#L27)

Disconnect all retained providers on the creating thread.

<a name="classatlas_1_1accessibility__host_1_1adapter_1a22222cfc19fbc063aca9dd624b8998da"></a>

### `adapter`

```cpp
atlas::accessibility_host::adapter::adapter(const adapter &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9ec831dc7a65bc0aa1492f55eb171f81f09bec89/libs/accessibility_host/include/atlas/accessibility_host/adapter.hpp#L28)

One native attachment.

<a name="classatlas_1_1accessibility__host_1_1adapter_1a75cacc454c1cd9215d0ec4677ff81b08"></a>

### `operator=`

```cpp
adapter & atlas::accessibility_host::adapter::operator=(const adapter &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9ec831dc7a65bc0aa1492f55eb171f81f09bec89/libs/accessibility_host/include/atlas/accessibility_host/adapter.hpp#L29)

One native attachment.

<a name="classatlas_1_1accessibility__host_1_1adapter_1a32b254158f1bdac5f78a2435db0227c2"></a>

### `notify`

```cpp
void atlas::accessibility_host::adapter::notify()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9ec831dc7a65bc0aa1492f55eb171f81f09bec89/libs/accessibility_host/include/atlas/accessibility_host/adapter.hpp#L30)

After semantic publication, raise committed-state change events.

<a name="classatlas_1_1accessibility__host_1_1adapter_1ad546744475f645728c54b8f543d110db"></a>

### `coordinates`

```cpp
screen_transform atlas::accessibility_host::adapter::coordinates() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9ec831dc7a65bc0aa1492f55eb171f81f09bec89/libs/accessibility_host/include/atlas/accessibility_host/adapter.hpp#L31)

Refresh after window movement/DPI changes.

