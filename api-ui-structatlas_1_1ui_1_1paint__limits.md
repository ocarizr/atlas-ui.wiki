# atlas::ui::paint_limits

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/e109a2c57046dbf797c640ba4b3b32a15e8e192e/libs/ui/include/atlas/ui/paint_engine.hpp#L36)

Admission limits are not whole-process memory quotas.

## Public Attrib

<a name="structatlas_1_1ui_1_1paint__limits_1ab3f971e784deecc1bfb3efae50e4e4fa"></a>

### `max_nodes`

```cpp
std::size_t atlas::ui::paint_limits::max_nodes = 65536
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e109a2c57046dbf797c640ba4b3b32a15e8e192e/libs/ui/include/atlas/ui/paint_engine.hpp#L38)

Captured node bound, including invisible containers.

<a name="structatlas_1_1ui_1_1paint__limits_1a3decea18579ff82a297cfe21f6067927"></a>

### `min_parallel_quads`

```cpp
std::size_t atlas::ui::paint_limits::min_parallel_quads = 4096
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e109a2c57046dbf797c640ba4b3b32a15e8e192e/libs/ui/include/atlas/ui/paint_engine.hpp#L39)

Minimum surviving rectangles before dispatch.

<a name="structatlas_1_1ui_1_1paint__limits_1a6b5245b0eb9a5c1ae2a7afacde9f62d7"></a>

### `max_chunks`

```cpp
std::uint32_t atlas::ui::paint_limits::max_chunks = 16
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e109a2c57046dbf797c640ba4b3b32a15e8e192e/libs/ui/include/atlas/ui/paint_engine.hpp#L40)

At most this many children plus one attached root.

<a name="structatlas_1_1ui_1_1paint__limits_1ab69499a5467356f3217c0a0fc63c3f3c"></a>

### `execution`

```cpp
paint_execution atlas::ui::paint_limits::execution = paint_execution::sequential
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e109a2c57046dbf797c640ba4b3b32a15e8e192e/libs/ui/include/atlas/ui/paint_engine.hpp#L41)

Explicit opt-in execution.

