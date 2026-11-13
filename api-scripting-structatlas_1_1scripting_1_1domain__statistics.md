# atlas::scripting::domain_statistics

[Library index](library-scripting)

[Source](https://github.com/ocarizr/atlas-ui/blob/2243c4173e59aa1598e50dea2fe660efa8147ddc/libs/scripting/include/atlas/scripting/domain.hpp#L53)

Domain observations; Lua bytes aggregate all instances, excluding host metadata.

## Public Attrib

<a name="structatlas_1_1scripting_1_1domain__statistics_1a19dd070db18159059b28fd9ada9e87b3"></a>

### `frame`

```cpp
std::uint64_t atlas::scripting::domain_statistics::frame = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2243c4173e59aa1598e50dea2fe660efa8147ddc/libs/scripting/include/atlas/scripting/domain.hpp#L55)

Last admitted logical frame.

<a name="structatlas_1_1scripting_1_1domain__statistics_1a76f4a7237e39847be82432eeb9bec78c"></a>

### `instances`

```cpp
std::size_t atlas::scripting::domain_statistics::instances = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2243c4173e59aa1598e50dea2fe660efa8147ddc/libs/scripting/include/atlas/scripting/domain.hpp#L56)

Retained behavior registrations.

<a name="structatlas_1_1scripting_1_1domain__statistics_1a92ef1d55f89d04c3354a26f6e1709a2d"></a>

### `enabled`

```cpp
std::size_t atlas::scripting::domain_statistics::enabled = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2243c4173e59aa1598e50dea2fe660efa8147ddc/libs/scripting/include/atlas/scripting/domain.hpp#L57)

Active behavior registrations.

<a name="structatlas_1_1scripting_1_1domain__statistics_1a126a42cdf10c9ecb5b1a4d9c9f1424ca"></a>

### `interpreters`

```cpp
std::size_t atlas::scripting::domain_statistics::interpreters = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2243c4173e59aa1598e50dea2fe660efa8147ddc/libs/scripting/include/atlas/scripting/domain.hpp#L58)

At most one physical interpreter.

<a name="structatlas_1_1scripting_1_1domain__statistics_1ab8cfd3a229fad4393d80bdf35ec6eb6d"></a>

### `lua_bytes`

```cpp
std::size_t atlas::scripting::domain_statistics::lua_bytes = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2243c4173e59aa1598e50dea2fe660efa8147ddc/libs/scripting/include/atlas/scripting/domain.hpp#L59)

Requested live Lua allocation bytes.

<a name="structatlas_1_1scripting_1_1domain__statistics_1af3d2a3f4f2b2d7019a5163ed8fd0c281"></a>

### `lua_peak_bytes`

```cpp
std::size_t atlas::scripting::domain_statistics::lua_peak_bytes = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2243c4173e59aa1598e50dea2fe660efa8147ddc/libs/scripting/include/atlas/scripting/domain.hpp#L60)

Peak aggregate Lua allocation bytes.

