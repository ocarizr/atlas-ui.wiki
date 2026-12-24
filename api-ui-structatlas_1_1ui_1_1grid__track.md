# atlas::ui::grid_track

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/ui/include/atlas/ui/grid_layout.hpp#L21)

A compact track value; automatic tracks use the canonical value zero.

## Public Attrib

<a name="structatlas_1_1ui_1_1grid__track_1ace60fe32d3a22b6c1da306c723db1c81"></a>

### `unit`

```cpp
grid_unit atlas::ui::grid_track::unit = grid_unit::automatic
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/ui/include/atlas/ui/grid_layout.hpp#L23)

Validated sizing policy.

<a name="structatlas_1_1ui_1_1grid__track_1a61bb67cf0855d4817a7031b1da23c05a"></a>

### `value`

```cpp
float atlas::ui::grid_track::value = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/ui/include/atlas/ui/grid_layout.hpp#L24)

Fixed size, positive fraction weight, or zero for automatic.

## Public Func

<a name="structatlas_1_1ui_1_1grid__track_1a4f55c7e13203f3caffeca4f40e9527bc"></a>

### `operator==`

```cpp
bool atlas::ui::grid_track::operator==(const grid_track &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/ui/include/atlas/ui/grid_layout.hpp#L25)

Exact geometry input equality.

