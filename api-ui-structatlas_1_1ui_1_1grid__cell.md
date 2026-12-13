# atlas::ui::grid_cell

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/78f376db5e30eb15215b9666e39a8d1cb600a8a7/libs/ui/include/atlas/ui/grid_layout.hpp#L53)

Explicit zero-based cell coordinates, independent of physical element slots.

## Public Attrib

<a name="structatlas_1_1ui_1_1grid__cell_1a045bcc3fa5f3973919b86322bb141767"></a>

### `row`

```cpp
std::uint32_t atlas::ui::grid_cell::row = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/78f376db5e30eb15215b9666e39a8d1cb600a8a7/libs/ui/include/atlas/ui/grid_layout.hpp#L55)

Logical row.

<a name="structatlas_1_1ui_1_1grid__cell_1a99035064a5370e7832761b595b9ddb16"></a>

### `column`

```cpp
std::uint32_t atlas::ui::grid_cell::column = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/78f376db5e30eb15215b9666e39a8d1cb600a8a7/libs/ui/include/atlas/ui/grid_layout.hpp#L56)

Logical column.

## Public Func

<a name="structatlas_1_1ui_1_1grid__cell_1accb386551cb68342a8caf1edc9c460b7"></a>

### `operator==`

```cpp
bool atlas::ui::grid_cell::operator==(const grid_cell &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/78f376db5e30eb15215b9666e39a8d1cb600a8a7/libs/ui/include/atlas/ui/grid_layout.hpp#L57)

Compare both coordinates.

