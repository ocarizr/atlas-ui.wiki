# atlas::scripting::synchronous_service

[Library index](library-scripting)

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/scripting/include/atlas/scripting/domain.hpp#L75)

Inexpensive synchronous capability implemented by a consuming project/add-on.

## Public Func

<a name="classatlas_1_1scripting_1_1synchronous__service_1af6bc11b726a93122b04c6206de2aa470"></a>

### `~synchronous_service`

```cpp
virtual atlas::scripting::synchronous_service::~synchronous_service()=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/scripting/include/atlas/scripting/domain.hpp#L78)

Release on the owner after instance retirement.

<a name="classatlas_1_1scripting_1_1synchronous__service_1a84529506a7d8f11dfbc0924842c1cad5"></a>

### `invoke`

```cpp
virtual std::vector< mvvm::value > atlas::scripting::synchronous_service::invoke(std::span< const mvvm::value > arguments)=0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/scripting/include/atlas/scripting/domain.hpp#L80)

Return owned scalars; heavy work belongs in requests.

