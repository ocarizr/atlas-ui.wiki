# atlas::ui::grid_definition

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/74a4bd9c6b2c8b2f97e9fdaac7795478f94f6b29/libs/ui/include/atlas/ui/grid_layout.hpp#L29)

At most one implicit axis; both explicit axes describe a fixed cell topology.

## Public Attrib

<a name="structatlas_1_1ui_1_1grid__definition_1a74646727244e27eafed10b49c165f866"></a>

### `columns`

```cpp
std::vector<grid_track> atlas::ui::grid_definition::columns {{grid_unit::fraction, 1}}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/74a4bd9c6b2c8b2f97e9fdaac7795478f94f6b29/libs/ui/include/atlas/ui/grid_layout.hpp#L31)

Empty means implicit columns.

<a name="structatlas_1_1ui_1_1grid__definition_1ac09ad071b23b0feb7f4b2060f77b36ef"></a>

### `rows`

```cpp
std::vector<grid_track> atlas::ui::grid_definition::rows {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/74a4bd9c6b2c8b2f97e9fdaac7795478f94f6b29/libs/ui/include/atlas/ui/grid_layout.hpp#L32)

Empty means implicit automatic rows.

<a name="structatlas_1_1ui_1_1grid__definition_1a84aa694a2e3ebf2b6a0f06c91db61933"></a>

### `column_gap`

```cpp
float atlas::ui::grid_definition::column_gap = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/74a4bd9c6b2c8b2f97e9fdaac7795478f94f6b29/libs/ui/include/atlas/ui/grid_layout.hpp#L33)

Finite nonnegative spacing, including internal span gaps.

<a name="structatlas_1_1ui_1_1grid__definition_1ab2f4ef4ab36eb3bf78fdeb481174d836"></a>

### `row_gap`

```cpp
float atlas::ui::grid_definition::row_gap = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/74a4bd9c6b2c8b2f97e9fdaac7795478f94f6b29/libs/ui/include/atlas/ui/grid_layout.hpp#L34)

Finite nonnegative spacing.

## Public Func

<a name="structatlas_1_1ui_1_1grid__definition_1acaa2b9a95a0caaca6f04f6948774a2a8"></a>

### `operator==`

```cpp
bool atlas::ui::grid_definition::operator==(const grid_definition &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/74a4bd9c6b2c8b2f97e9fdaac7795478f94f6b29/libs/ui/include/atlas/ui/grid_layout.hpp#L35)

Compare actual track values.

