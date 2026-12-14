# atlas::ui::canvas_axis

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/ui/include/atlas/ui/layout_slot.hpp#L18)

Positions are relative to parent content; offsets are signed logical units.

## Public Attrib

<a name="structatlas_1_1ui_1_1canvas__axis_1a46cf8e58d541523ddfc2f7a768b3b411"></a>

### `anchor_min`

```cpp
float atlas::ui::canvas_axis::anchor_min = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/ui/include/atlas/ui/layout_slot.hpp#L20)

Normalized leading anchor in [0, 1].

<a name="structatlas_1_1ui_1_1canvas__axis_1a4bca17b1c5ec6787fca7f8c117b5be73"></a>

### `anchor_max`

```cpp
float atlas::ui::canvas_axis::anchor_max = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/ui/include/atlas/ui/layout_slot.hpp#L21)

Normalized trailing anchor, at least anchor_min.

<a name="structatlas_1_1ui_1_1canvas__axis_1a6193fb64788e0df6aed064c5f9eea6c6"></a>

### `offset_min`

```cpp
float atlas::ui::canvas_axis::offset_min = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/ui/include/atlas/ui/layout_slot.hpp#L22)

Add to the leading anchor position.

<a name="structatlas_1_1ui_1_1canvas__axis_1a30f6bb5c6206f2b7bbd5bac7ba234315"></a>

### `offset_max`

```cpp
float atlas::ui::canvas_axis::offset_max = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/ui/include/atlas/ui/layout_slot.hpp#L23)

Subtract from the trailing anchor position.

<a name="structatlas_1_1ui_1_1canvas__axis_1a98c18550b997dcc0ebc0ed6556c38821"></a>

### `pivot`

```cpp
float atlas::ui::canvas_axis::pivot = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/ui/include/atlas/ui/layout_slot.hpp#L24)

Normalized alignment of the border within margin-reduced anchor space.

<a name="structatlas_1_1ui_1_1canvas__axis_1ae20c3ce1285c0bdccc9aa971c227bbfc"></a>

### `sizing`

```cpp
canvas_sizing atlas::ui::canvas_axis::sizing = canvas_sizing::desired
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/ui/include/atlas/ui/layout_slot.hpp#L25)

Independent per-axis sizing policy.

## Public Func

<a name="structatlas_1_1ui_1_1canvas__axis_1a834689b1b7d4739570d715b9e14d5182"></a>

### `operator==`

```cpp
bool atlas::ui::canvas_axis::operator==(const canvas_axis &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/ui/include/atlas/ui/layout_slot.hpp#L26)

Exact placement identity.

