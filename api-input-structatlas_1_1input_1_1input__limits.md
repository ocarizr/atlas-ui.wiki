# atlas::input::input_limits

[Library index](library-input)

[Source](https://github.com/ocarizr/atlas-ui/blob/55199d0e8ac2eb9d03d0d6c255abffa9973ec81c/libs/input/include/atlas/input/input_system.hpp#L87)

Capacity bounds are not process-memory or hardware-latency guarantees.

## Public Attrib

<a name="structatlas_1_1input_1_1input__limits_1a1042917609e82d5376b2bb1e84baee65"></a>

### `max_actions`

```cpp
std::size_t atlas::input::input_limits::max_actions = 256
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55199d0e8ac2eb9d03d0d6c255abffa9973ec81c/libs/input/include/atlas/input/input_system.hpp#L89)

At most 4096 actions.

<a name="structatlas_1_1input_1_1input__limits_1a28e884565fee3a4fc8643ce6a1622807"></a>

### `max_contexts`

```cpp
std::size_t atlas::input::input_limits::max_contexts = 32
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55199d0e8ac2eb9d03d0d6c255abffa9973ec81c/libs/input/include/atlas/input/input_system.hpp#L90)

At most 256 contexts.

<a name="structatlas_1_1input_1_1input__limits_1aaf45565fff323c7685e39a6c17b279ed"></a>

### `max_bindings`

```cpp
std::size_t atlas::input::input_limits::max_bindings = 1024
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55199d0e8ac2eb9d03d0d6c255abffa9973ec81c/libs/input/include/atlas/input/input_system.hpp#L91)

At most 16384 copied bindings.

<a name="structatlas_1_1input_1_1input__limits_1a21f96ac0ca7e2a59778214d5bc365bab"></a>

### `max_devices`

```cpp
std::size_t atlas::input::input_limits::max_devices = 16
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55199d0e8ac2eb9d03d0d6c255abffa9973ec81c/libs/input/include/atlas/input/input_system.hpp#L92)

Source/device instances, at most 256.

<a name="structatlas_1_1input_1_1input__limits_1a25e06a935642f73efe533be97ecba122"></a>

### `max_controls`

```cpp
std::size_t atlas::input::input_limits::max_controls = 1024
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55199d0e8ac2eb9d03d0d6c255abffa9973ec81c/libs/input/include/atlas/input/input_system.hpp#L93)

Retained control states, at most 16384.

<a name="structatlas_1_1input_1_1input__limits_1a4372c129b4767ac603cf811777072232"></a>

### `max_events`

```cpp
std::size_t atlas::input::input_limits::max_events = 256
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55199d0e8ac2eb9d03d0d6c255abffa9973ec81c/libs/input/include/atlas/input/input_system.hpp#L94)

Per dispatch, at most 4096.

<a name="structatlas_1_1input_1_1input__limits_1a12fd2bc6f9b60b44e62599bf0472d096"></a>

### `max_callbacks`

```cpp
std::size_t atlas::input::input_limits::max_callbacks = 4096
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55199d0e8ac2eb9d03d0d6c255abffa9973ec81c/libs/input/include/atlas/input/input_system.hpp#L95)

Raw/action callback attempts, at most 1048576.

