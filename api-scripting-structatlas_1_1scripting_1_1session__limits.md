# atlas::scripting::session_limits

[Library index](library-scripting)

[Source](https://github.com/ocarizr/atlas-ui/blob/78f376db5e30eb15215b9666e39a8d1cb600a8a7/libs/scripting/include/atlas/scripting/session.hpp#L42)

Per-session and per-call bounds; Lua C library work is not wall-clock preemptible.

## Public Attrib

<a name="structatlas_1_1scripting_1_1session__limits_1adb25a9870218bf7c8a6b868fdc563963"></a>

### `max_memory_bytes`

```cpp
std::size_t atlas::scripting::session_limits::max_memory_bytes = std::size_t{4} * 1024 * 1024
```

[Source](https://github.com/ocarizr/atlas-ui/blob/78f376db5e30eb15215b9666e39a8d1cb600a8a7/libs/scripting/include/atlas/scripting/session.hpp#L44)

Lua live bytes, cap 64 MiB.

<a name="structatlas_1_1scripting_1_1session__limits_1abdf71e6d28100aca96f548e79dc8fc78"></a>

### `max_source_bytes`

```cpp
std::size_t atlas::scripting::session_limits::max_source_bytes = 262144
```

[Source](https://github.com/ocarizr/atlas-ui/blob/78f376db5e30eb15215b9666e39a8d1cb600a8a7/libs/scripting/include/atlas/scripting/session.hpp#L45)

Text-only source, cap 1 MiB.

<a name="structatlas_1_1scripting_1_1session__limits_1a48902c8c240a825be65076ceb2eddac0"></a>

### `max_commands`

```cpp
std::size_t atlas::scripting::session_limits::max_commands = 64
```

[Source](https://github.com/ocarizr/atlas-ui/blob/78f376db5e30eb15215b9666e39a8d1cb600a8a7/libs/scripting/include/atlas/scripting/session.hpp#L46)

Per-call demands, cap 4096.

<a name="structatlas_1_1scripting_1_1session__limits_1a98b664a1efc7c8f2d41c146a5856e1c7"></a>

### `max_text_bytes`

```cpp
std::size_t atlas::scripting::session_limits::max_text_bytes = 65536
```

[Source](https://github.com/ocarizr/atlas-ui/blob/78f376db5e30eb15215b9666e39a8d1cb600a8a7/libs/scripting/include/atlas/scripting/session.hpp#L47)

Per-call command/input/result text, cap 1 MiB.

<a name="structatlas_1_1scripting_1_1session__limits_1abe254a8f72c6ff2100a3c0e727f1d594"></a>

### `max_pending_work`

```cpp
std::size_t atlas::scripting::session_limits::max_pending_work = 64
```

[Source](https://github.com/ocarizr/atlas-ui/blob/78f376db5e30eb15215b9666e39a8d1cb600a8a7/libs/scripting/include/atlas/scripting/session.hpp#L48)

Session-wide native work entries, cap 1024.

<a name="structatlas_1_1scripting_1_1session__limits_1aba6b385f781747e4a7a1b38e1b947a71"></a>

### `max_pending_bytes`

```cpp
std::size_t atlas::scripting::session_limits::max_pending_bytes = std::size_t{4} * 1024 * 1024
```

[Source](https://github.com/ocarizr/atlas-ui/blob/78f376db5e30eb15215b9666e39a8d1cb600a8a7/libs/scripting/include/atlas/scripting/session.hpp#L49)

Retained payload, cap 64 MiB.

<a name="structatlas_1_1scripting_1_1session__limits_1abae2df5aa57b933d33607f6bf9cb54a3"></a>

### `max_calls`

```cpp
std::uint32_t atlas::scripting::session_limits::max_calls = 256
```

[Source](https://github.com/ocarizr/atlas-ui/blob/78f376db5e30eb15215b9666e39a8d1cb600a8a7/libs/scripting/include/atlas/scripting/session.hpp#L50)

Per-frame VM calls, cap 65536.

<a name="structatlas_1_1scripting_1_1session__limits_1a6bb1b62b5657ea02fdce27b11577ea5b"></a>

### `max_instructions`

```cpp
std::uint32_t atlas::scripting::session_limits::max_instructions = 100000
```

[Source](https://github.com/ocarizr/atlas-ui/blob/78f376db5e30eb15215b9666e39a8d1cb600a8a7/libs/scripting/include/atlas/scripting/session.hpp#L51)

Per protected call including nested script code.

