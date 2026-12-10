# atlas::ui::paint_quad

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/9ec831dc7a65bc0aa1492f55eb171f81f09bec89/libs/ui/include/atlas/ui/paint_engine.hpp#L18)

Painter order is back-to-front; iterate in reverse for front-to-back candidates.

## Public Attrib

<a name="structatlas_1_1ui_1_1paint__quad_1ab33c238e1be875f8ab05ef7e47fe25f6"></a>

### `target`

```cpp
element_handle atlas::ui::paint_quad::target
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9ec831dc7a65bc0aa1492f55eb171f81f09bec89/libs/ui/include/atlas/ui/paint_engine.hpp#L20)

Source identity for diagnostics and future hit testing.

<a name="structatlas_1_1ui_1_1paint__quad_1a21af7fa2b0c79c382bcb2ec559d3b87c"></a>

### `bounds`

```cpp
layout_rect atlas::ui::paint_quad::bounds
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9ec831dc7a65bc0aa1492f55eb171f81f09bec89/libs/ui/include/atlas/ui/paint_engine.hpp#L21)

Axis-aligned viewport hull before clipping.

<a name="structatlas_1_1ui_1_1paint__quad_1a21d1db65613576d4d3c609ac6343feb9"></a>

### `clip`

```cpp
layout_rect atlas::ui::paint_quad::clip
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9ec831dc7a65bc0aa1492f55eb171f81f09bec89/libs/ui/include/atlas/ui/paint_engine.hpp#L22)

Intersected viewport/ancestor clip in logical coordinates.

<a name="structatlas_1_1ui_1_1paint__quad_1a05c6e89f0ad772e136b3b0f26bbabcc3"></a>

### `texture`

```cpp
std::uint64_t atlas::ui::paint_quad::texture = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9ec831dc7a65bc0aa1492f55eb171f81f09bec89/libs/ui/include/atlas/ui/paint_engine.hpp#L23)

Consumer-resolved resident key, not a native descriptor.

<a name="structatlas_1_1ui_1_1paint__quad_1a3caba9780e08b3485d138cd9218642bd"></a>

### `vertices`

```cpp
std::array<paint_vertex, 6> atlas::ui::paint_quad::vertices
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9ec831dc7a65bc0aa1492f55eb171f81f09bec89/libs/ui/include/atlas/ui/paint_engine.hpp#L24)

Ordered triangle-list geometry.

<a name="structatlas_1_1ui_1_1paint__quad_1aa0cb270fb9dd3c9dbb7643310afc6499"></a>

### `material`

```cpp
std::optional<material_style> atlas::ui::paint_quad::material {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9ec831dc7a65bc0aa1492f55eb171f81f09bec89/libs/ui/include/atlas/ui/paint_engine.hpp#L25)

Copied per-element shader values.

## Public Func

<a name="structatlas_1_1ui_1_1paint__quad_1a7982562426e8d4694b3f7692fd823b5b"></a>

### `operator==`

```cpp
bool atlas::ui::paint_quad::operator==(const paint_quad &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9ec831dc7a65bc0aa1492f55eb171f81f09bec89/libs/ui/include/atlas/ui/paint_engine.hpp#L26)

Exact deterministic output.

