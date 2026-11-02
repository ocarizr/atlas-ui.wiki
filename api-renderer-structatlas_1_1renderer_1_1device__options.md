# atlas::renderer::device_options

[Library index](library-renderer)

[Source](https://github.com/ocarizr/atlas-ui/blob/c557c09e4fdf210e19037e9b95061c7649c3242a/libs/renderer/include/atlas/renderer/renderer.hpp#L43)

Device-wide initialization and bounded coordinator waits.

## Public Attrib

<a name="structatlas_1_1renderer_1_1device__options_1a9c08ce68ab9a08cc4bc4a19296fff56c"></a>

### `adapter`

```cpp
adapter_preference atlas::renderer::device_options::adapter =
adapter_preference::prefer_hardware
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c557c09e4fdf210e19037e9b95061c7649c3242a/libs/renderer/include/atlas/renderer/renderer.hpp#L45)

Fall back to software if needed.

<a name="structatlas_1_1renderer_1_1device__options_1ad72acc4be172f7f7a606d65f863d0b81"></a>

### `debug`

```cpp
debug_validation atlas::renderer::device_options::debug =
debug_validation::when_available
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c557c09e4fdf210e19037e9b95061c7649c3242a/libs/renderer/include/atlas/renderer/renderer.hpp#L47)

Report whether validation was enabled.

<a name="structatlas_1_1renderer_1_1device__options_1abb6139d6d6568869c60b5b02e06d55db"></a>

### `gpu_wait_timeout_ms`

```cpp
std::uint32_t atlas::renderer::device_options::gpu_wait_timeout_ms = 5000
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c557c09e4fdf210e19037e9b95061c7649c3242a/libs/renderer/include/atlas/renderer/renderer.hpp#L49)

Diagnostic deadline, never a worker wait.

## Public Func

<a name="structatlas_1_1renderer_1_1device__options_1ac45879cbcd4068f88e8d68b328a61d71"></a>

### `validate`

```cpp
void atlas::renderer::device_options::validate() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c557c09e4fdf210e19037e9b95061c7649c3242a/libs/renderer/include/atlas/renderer/renderer.hpp#L50)

Reject zero timeout and invalid enum values.

