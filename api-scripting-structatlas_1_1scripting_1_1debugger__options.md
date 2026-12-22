# atlas::scripting::debugger_options

[Library index](library-scripting)

[Source](https://github.com/ocarizr/atlas-ui/blob/7835cb394208bcf116ec4aa66f5c896ce618cc91/libs/scripting/include/atlas/scripting/debugger.hpp#L39)

Verified LuaPanda source is supplied by tools/caller, never opened by the runtime.

## Public Attrib

<a name="structatlas_1_1scripting_1_1debugger__options_1a8254d82d7031a1684cba47fc323b365f"></a>

### `agent_source`

```cpp
std::string atlas::scripting::debugger_options::agent_source
```

[Source](https://github.com/ocarizr/atlas-ui/blob/7835cb394208bcf116ec4aa66f5c896ce618cc91/libs/scripting/include/atlas/scripting/debugger.hpp#L41)

Pinned debugger source, at most 512 KiB.

<a name="structatlas_1_1scripting_1_1debugger__options_1a898a18de7a454fe697378f489114fdbe"></a>

### `transport`

```cpp
std::shared_ptr<debug_transport> atlas::scripting::debugger_options::transport
```

[Source](https://github.com/ocarizr/atlas-ui/blob/7835cb394208bcf116ec4aa66f5c896ce618cc91/libs/scripting/include/atlas/scripting/debugger.hpp#L42)

Retained owner transport.

<a name="structatlas_1_1scripting_1_1debugger__options_1a0822352862758ab9ed9233645e868766"></a>

### `port`

```cpp
std::uint16_t atlas::scripting::debugger_options::port = 8818
```

[Source](https://github.com/ocarizr/atlas-ui/blob/7835cb394208bcf116ec4aa66f5c896ce618cc91/libs/scripting/include/atlas/scripting/debugger.hpp#L43)

Explicit per-VM endpoint; loopback is enforced by the adapter.

