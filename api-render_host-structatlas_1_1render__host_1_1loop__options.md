# atlas::render_host::loop_options

[Library index](library-render_host)

[Source](https://github.com/ocarizr/atlas-ui/blob/e109a2c57046dbf797c640ba4b3b32a15e8e192e/libs/render_host/include/atlas/render_host/render_loop.hpp#L46)

Explicit frame lead and shutdown diagnostics; executing work is additional to queue capacity.

## Public Attrib

<a name="structatlas_1_1render__host_1_1loop__options_1a527991dd7667ed9829fa927cf8ec5569"></a>

### `capacity`

```cpp
std::size_t atlas::render_host::loop_options::capacity = 2
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e109a2c57046dbf797c640ba4b3b32a15e8e192e/libs/render_host/include/atlas/render_host/render_loop.hpp#L48)

At most this many queued snapshots, plus one executing.

<a name="structatlas_1_1render__host_1_1loop__options_1aa463893ee092f072cea9fd9fa4a4aa61"></a>

### `drain_timeout_ms`

```cpp
std::uint32_t atlas::render_host::loop_options::drain_timeout_ms =
15000
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e109a2c57046dbf797c640ba4b3b32a15e8e192e/libs/render_host/include/atlas/render_host/render_loop.hpp#L49)

Diagnostic deadline while the owner continues pumping.

