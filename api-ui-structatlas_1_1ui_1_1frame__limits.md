# atlas::ui::frame_limits

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/ui/include/atlas/ui/frame_executor.hpp#L13)

Explicit admission limits, not a global scheduler or process-memory bound.

## Public Attrib

<a name="structatlas_1_1ui_1_1frame__limits_1af35b75be0c79b553661f72f413ad2a55"></a>

### `max_items`

```cpp
std::size_t atlas::ui::frame_limits::max_items = 65536
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/ui/include/atlas/ui/frame_executor.hpp#L15)

At most 1048576 inputs/outputs per work phase.

<a name="structatlas_1_1ui_1_1frame__limits_1a511f1754c57775ab3d88257f3fbca3b0"></a>

### `max_output_bytes`

```cpp
std::size_t atlas::ui::frame_limits::max_output_bytes =
std::size_t{64} * 1024 * 1024
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/ui/include/atlas/ui/frame_executor.hpp#L16)

Direct output storage, excluding nested allocations.

<a name="structatlas_1_1ui_1_1frame__limits_1a304d73de5f9bc726e2abf3aff05b33d0"></a>

### `max_phases`

```cpp
std::uint32_t atlas::ui::frame_limits::max_phases = 32
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/ui/include/atlas/ui/frame_executor.hpp#L18)

At most 64 distinct serial/work phase names per frame.

<a name="structatlas_1_1ui_1_1frame__limits_1ae63525b266e004887ecff7109ffc114f"></a>

### `min_parallel_items`

```cpp
std::size_t atlas::ui::frame_limits::min_parallel_items =
4096
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/ui/include/atlas/ui/frame_executor.hpp#L19)

Conservative small-work guard; tune per measured kernel.

<a name="structatlas_1_1ui_1_1frame__limits_1afd2bbd661e774a930a3f3a32bf31f1cc"></a>

### `grain`

```cpp
std::size_t atlas::ui::frame_limits::grain = 128
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/ui/include/atlas/ui/frame_executor.hpp#L21)

Minimum elements per coarse chunk; never zero.

<a name="structatlas_1_1ui_1_1frame__limits_1a3695cd4bacbfb4660a77f14c3a5d5299"></a>

### `max_chunks`

```cpp
std::uint32_t atlas::ui::frame_limits::max_chunks = 16
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/ui/include/atlas/ui/frame_executor.hpp#L22)

At most 64 attached children plus one root per phase.

<a name="structatlas_1_1ui_1_1frame__limits_1ad076a9c574bed2da76a2eecc4c09adfe"></a>

### `assignment`

```cpp
jobs::range_execution atlas::ui::frame_limits::assignment =
jobs::range_execution::chunks
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/ui/include/atlas/ui/frame_executor.hpp#L23)

Explicit worker assignment.

