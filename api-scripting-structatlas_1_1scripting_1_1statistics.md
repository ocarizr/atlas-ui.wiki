# atlas::scripting::statistics

[Library index](library-scripting)

[Source](https://github.com/ocarizr/atlas-ui/blob/c056c15da6ff429c2c5440b9b7c175d3a123aa7f/libs/scripting/include/atlas/scripting/session.hpp#L50)

Owner observations; byte accounting excludes host command payloads and vendor heaps.

## Public Attrib

<a name="structatlas_1_1scripting_1_1statistics_1ae7e86902788d36a86594d84b8ee2c4e1"></a>

### `frame`

```cpp
std::uint64_t atlas::scripting::statistics::frame = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c056c15da6ff429c2c5440b9b7c175d3a123aa7f/libs/scripting/include/atlas/scripting/session.hpp#L52)

Current frame selected by the composition root.

<a name="structatlas_1_1scripting_1_1statistics_1a2e64bfe36e04404d4e4f57c94a01cef9"></a>

### `calls`

```cpp
std::uint32_t atlas::scripting::statistics::calls = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c056c15da6ff429c2c5440b9b7c175d3a123aa7f/libs/scripting/include/atlas/scripting/session.hpp#L53)

Attempted calls in the current frame.

<a name="structatlas_1_1scripting_1_1statistics_1abb58085def922180065b79650fdeb700"></a>

### `lua_bytes`

```cpp
std::size_t atlas::scripting::statistics::lua_bytes = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c056c15da6ff429c2c5440b9b7c175d3a123aa7f/libs/scripting/include/atlas/scripting/session.hpp#L54)

Current requested Lua allocation bytes.

<a name="structatlas_1_1scripting_1_1statistics_1a55d1ea32d4669eca8d62611c66a2e21c"></a>

### `lua_peak_bytes`

```cpp
std::size_t atlas::scripting::statistics::lua_peak_bytes = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c056c15da6ff429c2c5440b9b7c175d3a123aa7f/libs/scripting/include/atlas/scripting/session.hpp#L55)

Peak live Lua bytes for the current generation.

<a name="structatlas_1_1scripting_1_1statistics_1af0f291596e8f1d794943124ddbcc93ce"></a>

### `pending_work`

```cpp
std::size_t atlas::scripting::statistics::pending_work = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c056c15da6ff429c2c5440b9b7c175d3a123aa7f/libs/scripting/include/atlas/scripting/session.hpp#L56)

Includes issued/completed work awaiting owner acceptance.

<a name="structatlas_1_1scripting_1_1statistics_1a0aed311625b5acf4a767ad7a6a61cdce"></a>

### `failed`

```cpp
bool atlas::scripting::statistics::failed = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c056c15da6ff429c2c5440b9b7c175d3a123aa7f/libs/scripting/include/atlas/scripting/session.hpp#L57)

Reload required; model committed state is retained.

