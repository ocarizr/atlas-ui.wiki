# atlas::ui::grid_layout

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/87301eb9205a6df3c701fc28b7ca20de97e474cf/libs/ui/include/atlas/ui/grid_layout.hpp#L39)

Cheap shared immutable policy copies keep vector storage out of every layout node.

## Public Func

<a name="classatlas_1_1ui_1_1grid__layout_1a075dd7fa1a15fb0133d3acdebae6c175"></a>

### `grid_layout`

```cpp
atlas::ui::grid_layout::grid_layout()=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/87301eb9205a6df3c701fc28b7ca20de97e474cf/libs/ui/include/atlas/ui/grid_layout.hpp#L42)

One weighted column with implicit automatic rows.

<a name="classatlas_1_1ui_1_1grid__layout_1ac4a4ac955126ef1f26e3d604220ebd02"></a>

### `grid_layout`

```cpp
atlas::ui::grid_layout::grid_layout(grid_definition definition)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/87301eb9205a6df3c701fc28b7ca20de97e474cf/libs/ui/include/atlas/ui/grid_layout.hpp#L43)

Validate before retaining immutable data.

<a name="classatlas_1_1ui_1_1grid__layout_1a00ffdd8d1714d26ee537ffcaea039cb1"></a>

### `definition`

```cpp
const grid_definition & atlas::ui::grid_layout::definition() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/87301eb9205a6df3c701fc28b7ca20de97e474cf/libs/ui/include/atlas/ui/grid_layout.hpp#L44)

Stable borrowed immutable track input.

<a name="classatlas_1_1ui_1_1grid__layout_1ad8bcef6dd3a681d70e4db519582dd684"></a>

### `operator==`

```cpp
bool atlas::ui::grid_layout::operator==(const grid_layout &other) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/87301eb9205a6df3c701fc28b7ca20de97e474cf/libs/ui/include/atlas/ui/grid_layout.hpp#L46)

Exact value equality, with identity fast path.

