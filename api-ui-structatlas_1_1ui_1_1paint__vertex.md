# atlas::ui::paint_vertex

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a6fad612004ba7d61c4d8ed71319990957bb25/libs/ui/include/atlas/ui/paint_engine.hpp#L10)

Fixed value-only vertex independent of the renderer ABI.

## Public Attrib

<a name="structatlas_1_1ui_1_1paint__vertex_1a69bd40ee0f5f9416700803a865243d0a"></a>

### `position`

```cpp
layout_point atlas::ui::paint_vertex::position
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a6fad612004ba7d61c4d8ed71319990957bb25/libs/ui/include/atlas/ui/paint_engine.hpp#L12)

Logical viewport position, including inherited translation.

<a name="structatlas_1_1ui_1_1paint__vertex_1a14c53db5c29eb6dd2387eebd88a6fba7"></a>

### `uv`

```cpp
layout_point atlas::ui::paint_vertex::uv
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a6fad612004ba7d61c4d8ed71319990957bb25/libs/ui/include/atlas/ui/paint_engine.hpp#L13)

Normalized texture coordinates.

<a name="structatlas_1_1ui_1_1paint__vertex_1a62a2ce42d5e3d4feaba849d235a9bdc9"></a>

### `color`

```cpp
std::array<float, 4> atlas::ui::paint_vertex::color
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a6fad612004ba7d61c4d8ed71319990957bb25/libs/ui/include/atlas/ui/paint_engine.hpp#L14)

Straight-alpha color including inherited opacity.

## Public Func

<a name="structatlas_1_1ui_1_1paint__vertex_1a79f5eec6b4105cb72b4b758c27475b17"></a>

### `operator==`

```cpp
bool atlas::ui::paint_vertex::operator==(const paint_vertex &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a6fad612004ba7d61c4d8ed71319990957bb25/libs/ui/include/atlas/ui/paint_engine.hpp#L15)

Reference numeric comparison.

