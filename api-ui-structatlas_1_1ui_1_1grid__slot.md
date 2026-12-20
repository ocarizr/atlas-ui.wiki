# atlas::ui::grid_slot

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/ui/include/atlas/ui/grid_layout.hpp#L61)

Missing position uses stable sparse auto-placement around explicit occupied cells.

## Public Attrib

<a name="structatlas_1_1ui_1_1grid__slot_1a2b5a08aa434dc9b73f297118e1ede100"></a>

### `position`

```cpp
std::optional<grid_cell> atlas::ui::grid_slot::position {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/ui/include/atlas/ui/grid_layout.hpp#L64)

Set both coordinates together, or use automatic placement.

<a name="structatlas_1_1ui_1_1grid__slot_1ae23bc4e0945395aa5eda8294da44b68d"></a>

### `row_span`

```cpp
std::uint32_t atlas::ui::grid_slot::row_span = 1
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/ui/include/atlas/ui/grid_layout.hpp#L65)

Positive number of rows.

<a name="structatlas_1_1ui_1_1grid__slot_1a9624378fbcef8d78585f1cc6c056713b"></a>

### `column_span`

```cpp
std::uint32_t atlas::ui::grid_slot::column_span = 1
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/ui/include/atlas/ui/grid_layout.hpp#L66)

Positive number of columns.

## Public Func

<a name="structatlas_1_1ui_1_1grid__slot_1a8705c8766b74f10d3aa357b2afc906b7"></a>

### `operator==`

```cpp
bool atlas::ui::grid_slot::operator==(const grid_slot &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/ui/include/atlas/ui/grid_layout.hpp#L67)

Exact authored metadata equality.

