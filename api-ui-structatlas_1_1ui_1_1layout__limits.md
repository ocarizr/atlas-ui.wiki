# atlas::ui::layout_limits

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/ui/include/atlas/ui/layout_engine.hpp#L13)

Explicit work limits, not global memory quotas.

## Public Attrib

<a name="structatlas_1_1ui_1_1layout__limits_1a2f5e1ceffca3c4cbb32171816b05944d"></a>

### `max_nodes`

```cpp
std::size_t atlas::ui::layout_limits::max_nodes = 65536
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/ui/include/atlas/ui/layout_engine.hpp#L15)

Supported range is 1..65536.

<a name="structatlas_1_1ui_1_1layout__limits_1a348ad3bd6b879f72acaa9b7ca7abce66"></a>

### `min_parallel_nodes`

```cpp
std::size_t atlas::ui::layout_limits::min_parallel_nodes = 4096
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/ui/include/atlas/ui/layout_engine.hpp#L16)

Small forests stay on the coordinator.

<a name="structatlas_1_1ui_1_1layout__limits_1a7aabb587d785e3dbbb0c8bde7379ef1d"></a>

### `max_chunks`

```cpp
std::uint32_t atlas::ui::layout_limits::max_chunks = 16
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/ui/include/atlas/ui/layout_engine.hpp#L17)

Root chunk cap; one disables job admission.

<a name="structatlas_1_1ui_1_1layout__limits_1ae2ea8fcd7914ad3c72023bc154b5a668"></a>

### `subtree_grain`

```cpp
std::size_t atlas::ui::layout_limits::subtree_grain = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/ui/include/atlas/ui/layout_engine.hpp#L18)

Zero disables intra-root jobs; otherwise minimum split size.

<a name="structatlas_1_1ui_1_1layout__limits_1aeca8b5eea2dd0ad81d4431df4fbc07b5"></a>

### `assignment`

```cpp
jobs::range_execution atlas::ui::layout_limits::assignment =
jobs::range_execution::chunks
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/ui/include/atlas/ui/layout_engine.hpp#L19)

Explicit worker assignment.

