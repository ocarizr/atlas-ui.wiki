# atlas::ui::layout_geometry

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a6fad612004ba7d61c4d8ed71319990957bb25/libs/ui/include/atlas/ui/layout_types.hpp#L69)

Measured natural size and arranged border rectangle.

## Public Attrib

<a name="structatlas_1_1ui_1_1layout__geometry_1a3d15d6a666af107c38ff9e598495342b"></a>

### `desired`

```cpp
layout_extent atlas::ui::layout_geometry::desired
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a6fad612004ba7d61c4d8ed71319990957bb25/libs/ui/include/atlas/ui/layout_types.hpp#L71)

Size after requested overrides and own constraints.

<a name="structatlas_1_1ui_1_1layout__geometry_1a8ff8a09e61879e20afdbff4f60302b08"></a>

### `bounds`

```cpp
layout_rect atlas::ui::layout_geometry::bounds
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a6fad612004ba7d61c4d8ed71319990957bb25/libs/ui/include/atlas/ui/layout_types.hpp#L72)

Final slot-constrained border rectangle.

## Public Func

<a name="structatlas_1_1ui_1_1layout__geometry_1a9152ec805c1a69668c8e7042c22822f2"></a>

### `operator==`

```cpp
bool atlas::ui::layout_geometry::operator==(const layout_geometry &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a6fad612004ba7d61c4d8ed71319990957bb25/libs/ui/include/atlas/ui/layout_types.hpp#L73)

Compare computed state.

