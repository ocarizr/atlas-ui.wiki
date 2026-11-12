# atlas::scripting::synchronous_service

[Library index](library-scripting)

[Source](https://github.com/ocarizr/atlas-ui/blob/e9e0b061dfc7f6aeaa5fd657c567db3bd9eeafe9/libs/scripting/include/atlas/scripting/domain.hpp#L64)

Inexpensive synchronous capability implemented by a consuming project/add-on.

## Public Func

<a name="classatlas_1_1scripting_1_1synchronous__service_1af6bc11b726a93122b04c6206de2aa470"></a>

### `~synchronous_service`

```cpp
virtual atlas::scripting::synchronous_service::~synchronous_service()=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e9e0b061dfc7f6aeaa5fd657c567db3bd9eeafe9/libs/scripting/include/atlas/scripting/domain.hpp#L67)

Release on the owner after instance retirement.

<a name="classatlas_1_1scripting_1_1synchronous__service_1a84529506a7d8f11dfbc0924842c1cad5"></a>

### `invoke`

```cpp
virtual std::vector< mvvm::value > atlas::scripting::synchronous_service::invoke(std::span< const mvvm::value > arguments)=0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e9e0b061dfc7f6aeaa5fd657c567db3bd9eeafe9/libs/scripting/include/atlas/scripting/domain.hpp#L69)

Return owned scalars; heavy work belongs in requests.

