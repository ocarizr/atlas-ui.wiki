# atlas::scripting::synchronous_service

[Library index](library-scripting)

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/scripting/include/atlas/scripting/domain.hpp#L75)

Inexpensive synchronous capability implemented by a consuming project/add-on.

## Public Func

<a name="classatlas_1_1scripting_1_1synchronous__service_1af6bc11b726a93122b04c6206de2aa470"></a>

### `~synchronous_service`

```cpp
virtual atlas::scripting::synchronous_service::~synchronous_service()=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/scripting/include/atlas/scripting/domain.hpp#L78)

Release on the owner after instance retirement.

<a name="classatlas_1_1scripting_1_1synchronous__service_1ae2b7b967a763596b14d1794967a17841"></a>

### `invoke`

```cpp
virtual service_result atlas::scripting::synchronous_service::invoke(std::span< const mvvm::value > arguments)=0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/scripting/include/atlas/scripting/domain.hpp#L80)

Return owned scalars; heavy work belongs in requests.

