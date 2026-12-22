# atlas::ui::scroll_geometry

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui/include/atlas/ui/layout_types.hpp#L93)

Immutable scroll presentation in untransformed logical layout coordinates.

## Public Attrib

<a name="structatlas_1_1ui_1_1scroll__geometry_1a5d529c0319bf4a1f970716ee6b66cd3f"></a>

### `viewport`

```cpp
layout_rect atlas::ui::scroll_geometry::viewport {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui/include/atlas/ui/layout_types.hpp#L95)

Content clip inside owner padding, before ancestor transforms.

<a name="structatlas_1_1ui_1_1scroll__geometry_1a2b7768ede39149c00d765717436431f8"></a>

### `extent`

```cpp
layout_extent atlas::ui::scroll_geometry::extent {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui/include/atlas/ui/layout_types.hpp#L96)

Content outer extent, including margins and its own padding.

<a name="structatlas_1_1ui_1_1scroll__geometry_1a18cc0aad9f1242125aad2d24d60e6cb8"></a>

### `offset`

```cpp
layout_point atlas::ui::scroll_geometry::offset {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui/include/atlas/ui/layout_types.hpp#L97)

Effective finite clamped position; disabled axes are zero.

<a name="structatlas_1_1ui_1_1scroll__geometry_1a3a07fb1458a774078867ce78e392d3c5"></a>

### `range`

```cpp
layout_point atlas::ui::scroll_geometry::range {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui/include/atlas/ui/layout_types.hpp#L98)

Maximum offset on each enabled axis.

## Public Func

<a name="structatlas_1_1ui_1_1scroll__geometry_1a1482d2d73de1cef0ea5a8effe944d0c6"></a>

### `operator==`

```cpp
bool atlas::ui::scroll_geometry::operator==(const scroll_geometry &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui/include/atlas/ui/layout_types.hpp#L99)

Compare published state.

