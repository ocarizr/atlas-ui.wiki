# atlas::ui::virtual_list_limits

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui/include/atlas/ui/virtual_list.hpp#L32)

Explicit admission and bounded worker grain; no job is created per logical item.

## Public Attrib

<a name="structatlas_1_1ui_1_1virtual__list__limits_1a5cd50a56a9f5789c2c0e435a8370a525"></a>

### `max_realized`

```cpp
std::size_t atlas::ui::virtual_list_limits::max_realized = 128
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui/include/atlas/ui/virtual_list.hpp#L34)

Visible plus overscan rows; overflow rejects the update.

<a name="structatlas_1_1ui_1_1virtual__list__limits_1aa186276bb03592f47282971fc6884d7b"></a>

### `overscan`

```cpp
std::size_t atlas::ui::virtual_list_limits::overscan = 2
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui/include/atlas/ui/virtual_list.hpp#L35)

Maximum extra rows on each edge.

<a name="structatlas_1_1ui_1_1virtual__list__limits_1a02b2c4317e6695493b3a6a43d898444e"></a>

### `max_nodes_per_row`

```cpp
std::size_t atlas::ui::virtual_list_limits::max_nodes_per_row = 16
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui/include/atlas/ui/virtual_list.hpp#L36)

Factory subtree admission, including the row root.

<a name="structatlas_1_1ui_1_1virtual__list__limits_1ac440d9f27688698751a5ce5de90a0557"></a>

### `max_bindings_per_row`

```cpp
std::size_t atlas::ui::virtual_list_limits::max_bindings_per_row = 8
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui/include/atlas/ui/virtual_list.hpp#L37)

Includes the automatic focusable row root.

<a name="structatlas_1_1ui_1_1virtual__list__limits_1a5c9cae25a92c048910940473bb0518ca"></a>

### `min_parallel_items`

```cpp
std::size_t atlas::ui::virtual_list_limits::min_parallel_items = 4096
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui/include/atlas/ui/virtual_list.hpp#L38)

Exact metadata normally runs inline.

<a name="structatlas_1_1ui_1_1virtual__list__limits_1ab1da9af97ec27c55786d8cf2d2c3175a"></a>

### `grain`

```cpp
std::size_t atlas::ui::virtual_list_limits::grain = 128
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui/include/atlas/ui/virtual_list.hpp#L39)

Coarse metadata ranges when explicitly tuned above the crossover.

<a name="structatlas_1_1ui_1_1virtual__list__limits_1a39554ea96df6431d779c95f35c18575f"></a>

### `max_chunks`

```cpp
std::uint32_t atlas::ui::virtual_list_limits::max_chunks = 16
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui/include/atlas/ui/virtual_list.hpp#L40)

Shared dispatcher admission bound.

