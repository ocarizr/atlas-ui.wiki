# atlas::ui::scrollbar_geometry

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/ui/include/atlas/ui/scrollbar.hpp#L36)

Derived track/thumb state before the element's presentation transform.

## Public Attrib

<a name="structatlas_1_1ui_1_1scrollbar__geometry_1aa86cbbfeeaf6cdda0a6409ffd872b360"></a>

### `viewport`

```cpp
element_handle atlas::ui::scrollbar_geometry::viewport {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/ui/include/atlas/ui/scrollbar.hpp#L38)

Controlled scroll-owner identity.

<a name="structatlas_1_1ui_1_1scrollbar__geometry_1a2294b168ca04134923d6f44875e77d02"></a>

### `axis`

```cpp
scroll_axis atlas::ui::scrollbar_geometry::axis = scroll_axis::vertical
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/ui/include/atlas/ui/scrollbar.hpp#L39)

Axis shared by paint and pointer input.

<a name="structatlas_1_1ui_1_1scrollbar__geometry_1acd58d2d4d5251fab64cdd52f194b2d75"></a>

### `track`

```cpp
layout_rect atlas::ui::scrollbar_geometry::track {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/ui/include/atlas/ui/scrollbar.hpp#L40)

Chrome element border, in layout coordinates.

<a name="structatlas_1_1ui_1_1scrollbar__geometry_1adeff109f76a5de5f9f94d15d178aa73d"></a>

### `thumb`

```cpp
layout_rect atlas::ui::scrollbar_geometry::thumb {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/ui/include/atlas/ui/scrollbar.hpp#L41)

Finite contained thumb; zero-range uses the entire track.

<a name="structatlas_1_1ui_1_1scrollbar__geometry_1a9ea8c35c9d7a950834071a5ccd3d401a"></a>

### `visible`

```cpp
bool atlas::ui::scrollbar_geometry::visible = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/ui/include/atlas/ui/scrollbar.hpp#L42)

Includes the zero-range authoring policy.

<a name="structatlas_1_1ui_1_1scrollbar__geometry_1a3bc2a0b674775296dfb9fb70d7263d7b"></a>

### `enabled`

```cpp
bool atlas::ui::scrollbar_geometry::enabled = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/ui/include/atlas/ui/scrollbar.hpp#L43)

Positive range and nonzero finite track travel.

<a name="structatlas_1_1ui_1_1scrollbar__geometry_1a53fc5e30c3944377d0103e318a318fd3"></a>

### `color`

```cpp
std::array<float, 4> atlas::ui::scrollbar_geometry::color {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/ui/include/atlas/ui/scrollbar.hpp#L44)

Retained thumb tint.

## Public Func

<a name="structatlas_1_1ui_1_1scrollbar__geometry_1a089761da8bfaef4b39dd1c8873232abd"></a>

### `operator==`

```cpp
bool atlas::ui::scrollbar_geometry::operator==(const scrollbar_geometry &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/ui/include/atlas/ui/scrollbar.hpp#L45)

Exact numeric comparison.

