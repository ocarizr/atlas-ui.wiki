# atlas::ui::paint_style

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/a2a5fd84747ff6a57d8fceab930b086d27da5fd5/libs/ui/include/atlas/ui/paint_style.hpp#L14)

Sparse component; no graphics resource or platform SDK dependency.

## Public Attrib

<a name="structatlas_1_1ui_1_1paint__style_1ac0fa0518c6d07ebd0b893f0548bb0bf9"></a>

### `fill`

```cpp
bool atlas::ui::paint_style::fill = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a2a5fd84747ff6a57d8fceab930b086d27da5fd5/libs/ui/include/atlas/ui/paint_style.hpp#L16)

Draw this border rectangle; containers need not have a background.

<a name="structatlas_1_1ui_1_1paint__style_1a24fbffb4aaaeda3998279756073f607b"></a>

### `clip`

```cpp
bool atlas::ui::paint_style::clip = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a2a5fd84747ff6a57d8fceab930b086d27da5fd5/libs/ui/include/atlas/ui/paint_style.hpp#L17)

Intersect this translated border with the inherited rectangular clip.

<a name="structatlas_1_1ui_1_1paint__style_1ad33425331b035048c9d425a467156703"></a>

### `layer`

```cpp
std::int32_t atlas::ui::paint_style::layer = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a2a5fd84747ff6a57d8fceab930b086d27da5fd5/libs/ui/include/atlas/ui/paint_style.hpp#L18)

Smaller is foreground; each element isolates its descendants.

<a name="structatlas_1_1ui_1_1paint__style_1a525cad4cf2f6364dd3a2b3f68a6f11a8"></a>

### `color`

```cpp
std::array<float, 4> atlas::ui::paint_style::color {1, 1, 1, 1}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a2a5fd84747ff6a57d8fceab930b086d27da5fd5/libs/ui/include/atlas/ui/paint_style.hpp#L19)

Straight-alpha linear RGBA in [0,1].

<a name="structatlas_1_1ui_1_1paint__style_1af58a309e28c05bf25add7a9bb8cb3d25"></a>

### `texture`

```cpp
std::uint64_t atlas::ui::paint_style::texture = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a2a5fd84747ff6a57d8fceab930b086d27da5fd5/libs/ui/include/atlas/ui/paint_style.hpp#L20)

Zero means solid; nonzero is a consumer-resolved resident key.

<a name="structatlas_1_1ui_1_1paint__style_1a3a233c82db65dcd7d37835fefdcab57f"></a>

### `uv`

```cpp
layout_rect atlas::ui::paint_style::uv {0, 0, 1, 1}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a2a5fd84747ff6a57d8fceab930b086d27da5fd5/libs/ui/include/atlas/ui/paint_style.hpp#L21)

Finite normalized texture region, nonnegative extent.

<a name="structatlas_1_1ui_1_1paint__style_1ab32b0c2677586bb15478b23131c27102"></a>

### `translation`

```cpp
layout_point atlas::ui::paint_style::translation {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a2a5fd84747ff6a57d8fceab930b086d27da5fd5/libs/ui/include/atlas/ui/paint_style.hpp#L22)

Finite paint-only offset inherited by descendants.

<a name="structatlas_1_1ui_1_1paint__style_1adcebf74b87cd7fd92dbde7d020b7b312"></a>

### `image`

```cpp
std::optional<image_sampling> atlas::ui::paint_style::image
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a2a5fd84747ff6a57d8fceab930b086d27da5fd5/libs/ui/include/atlas/ui/paint_style.hpp#L23)

Aspect fitting uses metadata without reading pixels.

<a name="structatlas_1_1ui_1_1paint__style_1aa7e14719e4bcd5e376fc1f01b36285ee"></a>

### `scale`

```cpp
layout_point atlas::ui::paint_style::scale {1, 1}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a2a5fd84747ff6a57d8fceab930b086d27da5fd5/libs/ui/include/atlas/ui/paint_style.hpp#L24)

Nonnegative scale around the visual origin.

<a name="structatlas_1_1ui_1_1paint__style_1abace2279dcdf527a256e831614860943"></a>

### `rotation`

```cpp
float atlas::ui::paint_style::rotation = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a2a5fd84747ff6a57d8fceab930b086d27da5fd5/libs/ui/include/atlas/ui/paint_style.hpp#L25)

Clockwise rotation in degrees around the visual origin.

<a name="structatlas_1_1ui_1_1paint__style_1a97b30ca0d3d8c906666b10298e07fc62"></a>

### `material`

```cpp
std::optional<material_style> atlas::ui::paint_style::material {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a2a5fd84747ff6a57d8fceab930b086d27da5fd5/libs/ui/include/atlas/ui/paint_style.hpp#L26)

Optional resolved built-in pixel material.

## Public Func

<a name="structatlas_1_1ui_1_1paint__style_1a783f79f278be70957c294617cc80d005"></a>

### `operator==`

```cpp
bool atlas::ui::paint_style::operator==(const paint_style &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a2a5fd84747ff6a57d8fceab930b086d27da5fd5/libs/ui/include/atlas/ui/paint_style.hpp#L27)

Exact appearance comparison.

