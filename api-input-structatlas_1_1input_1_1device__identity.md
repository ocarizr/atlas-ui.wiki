# atlas::input::device_identity

[Library index](library-input)

[Source](https://github.com/ocarizr/atlas-ui/blob/a7b8de968bb41a6f931b30175a4ff14df8d65c91/libs/input/include/atlas/input/events.hpp#L21)

Never an OS pointer, HWND or borrowed SDK object.

## Public Attrib

<a name="structatlas_1_1input_1_1device__identity_1ac0dceef7109021d89a78b09fb661cbff"></a>

### `id`

```cpp
std::uint64_t atlas::input::device_identity::id = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a7b8de968bb41a6f931b30175a4ff14df8d65c91/libs/input/include/atlas/input/events.hpp#L23)

Backend identity, scoped by source; reconnects need a new ID.

<a name="structatlas_1_1input_1_1device__identity_1a2fb80e69fe0ea62756786bff5fd12ef1"></a>

### `kind`

```cpp
device_kind atlas::input::device_identity::kind = device_kind::keyboard
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a7b8de968bb41a6f931b30175a4ff14df8d65c91/libs/input/include/atlas/input/events.hpp#L24)

Device family.

## Public Func

<a name="structatlas_1_1input_1_1device__identity_1a575f1fd0507180a2dd2e9d65b92d9d38"></a>

### `operator==`

```cpp
bool atlas::input::device_identity::operator==(const device_identity &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a7b8de968bb41a6f931b30175a4ff14df8d65c91/libs/input/include/atlas/input/events.hpp#L25)

Compare identity and family.

