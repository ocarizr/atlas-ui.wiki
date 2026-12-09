# atlas::scripting::service_definition

[Library index](library-scripting)

[Source](https://github.com/ocarizr/atlas-ui/blob/ee8dac62663731f5b09ac0cd49bce4b715d92cea/libs/scripting/include/atlas/scripting/domain.hpp#L75)

Exact scalar protocol around a project-provided synchronous capability.

## Public Attrib

<a name="structatlas_1_1scripting_1_1service__definition_1a24a9297fd78f41ceb625650e7a823993"></a>

### `name`

```cpp
std::string atlas::scripting::service_definition::name
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ee8dac62663731f5b09ac0cd49bce4b715d92cea/libs/scripting/include/atlas/scripting/domain.hpp#L77)

Stable capability identity.

<a name="structatlas_1_1scripting_1_1service__definition_1a2542306b8f5831a63e939c9ca321e93b"></a>

### `parameters`

```cpp
std::vector<mvvm::value_type> atlas::scripting::service_definition::parameters
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ee8dac62663731f5b09ac0cd49bce4b715d92cea/libs/scripting/include/atlas/scripting/domain.hpp#L78)

At most 32 exact argument types.

<a name="structatlas_1_1scripting_1_1service__definition_1a10a255812514a35e794eb1d6511b2532"></a>

### `results`

```cpp
std::vector<mvvm::value_type> atlas::scripting::service_definition::results
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ee8dac62663731f5b09ac0cd49bce4b715d92cea/libs/scripting/include/atlas/scripting/domain.hpp#L79)

At most 32 exact result types.

<a name="structatlas_1_1scripting_1_1service__definition_1ae617157a64dd21d1279c84fb223c9f49"></a>

### `implementation`

```cpp
std::shared_ptr<synchronous_service> atlas::scripting::service_definition::implementation
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ee8dac62663731f5b09ac0cd49bce4b715d92cea/libs/scripting/include/atlas/scripting/domain.hpp#L80)

Retained owner-thread implementation.

