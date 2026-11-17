# atlas::ui::paint_limits

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/0329606b84469bc63b7e1580f8d3f272e27ab5ea/libs/ui/include/atlas/ui/paint_engine.hpp#L37)

Admission limits are not whole-process memory quotas.

## Public Attrib

<a name="structatlas_1_1ui_1_1paint__limits_1ab3f971e784deecc1bfb3efae50e4e4fa"></a>

### `max_nodes`

```cpp
std::size_t atlas::ui::paint_limits::max_nodes = 65536
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0329606b84469bc63b7e1580f8d3f272e27ab5ea/libs/ui/include/atlas/ui/paint_engine.hpp#L39)

Captured node bound, including invisible containers.

<a name="structatlas_1_1ui_1_1paint__limits_1a3decea18579ff82a297cfe21f6067927"></a>

### `min_parallel_quads`

```cpp
std::size_t atlas::ui::paint_limits::min_parallel_quads = 4096
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0329606b84469bc63b7e1580f8d3f272e27ab5ea/libs/ui/include/atlas/ui/paint_engine.hpp#L40)

Minimum surviving rectangles before dispatch.

<a name="structatlas_1_1ui_1_1paint__limits_1a6b5245b0eb9a5c1ae2a7afacde9f62d7"></a>

### `max_chunks`

```cpp
std::uint32_t atlas::ui::paint_limits::max_chunks = 16
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0329606b84469bc63b7e1580f8d3f272e27ab5ea/libs/ui/include/atlas/ui/paint_engine.hpp#L41)

At most this many children plus one attached root.

<a name="structatlas_1_1ui_1_1paint__limits_1ab69499a5467356f3217c0a0fc63c3f3c"></a>

### `execution`

```cpp
paint_execution atlas::ui::paint_limits::execution = paint_execution::sequential
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0329606b84469bc63b7e1580f8d3f272e27ab5ea/libs/ui/include/atlas/ui/paint_engine.hpp#L42)

Explicit opt-in execution.

