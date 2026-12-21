# atlas::ui::material_style

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/0f21f5e4a04da60da97b005e75d550a19c417fdf/libs/ui/include/atlas/ui/material.hpp#L18)

Validated material defaults or resolved per-element values.

## Public Attrib

<a name="structatlas_1_1ui_1_1material__style_1a7f2e9327c85d433532e52d47a7569a2a"></a>

### `kind`

```cpp
material_kind atlas::ui::material_style::kind = material_kind::texture
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0f21f5e4a04da60da97b005e75d550a19c417fdf/libs/ui/include/atlas/ui/material.hpp#L20)

Pixel program identity.

<a name="structatlas_1_1ui_1_1material__style_1a0e8e4179c2626d5d308d2f7d75f2bd14"></a>

### `tint`

```cpp
std::array<float, 4> atlas::ui::material_style::tint {1, 1, 1, 1}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0f21f5e4a04da60da97b005e75d550a19c417fdf/libs/ui/include/atlas/ui/material.hpp#L21)

Straight-alpha linear RGBA multiplier.

<a name="structatlas_1_1ui_1_1material__style_1afca22b5f5d432b456b3984477c818eed"></a>

### `radius`

```cpp
std::array<float, 4> atlas::ui::material_style::radius {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0f21f5e4a04da60da97b005e75d550a19c417fdf/libs/ui/include/atlas/ui/material.hpp#L22)

Top-left, top-right, bottom-left, bottom-right.

<a name="structatlas_1_1ui_1_1material__style_1a21a0f55f0aebb7b510e6fc154c880a37"></a>

### `bevel`

```cpp
float atlas::ui::material_style::bevel = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0f21f5e4a04da60da97b005e75d550a19c417fdf/libs/ui/include/atlas/ui/material.hpp#L23)

Mix each rounded corner into its chamfer.

<a name="structatlas_1_1ui_1_1material__style_1a3d37e67fbc07e10e2e427e791ff192ca"></a>

### `scale`

```cpp
float atlas::ui::material_style::scale = 1
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0f21f5e4a04da60da97b005e75d550a19c417fdf/libs/ui/include/atlas/ui/material.hpp#L24)

Shape-local scale about its center, up to two.

<a name="structatlas_1_1ui_1_1material__style_1a928fbf354d2a0fdc96b7b8a916da58fe"></a>

### `morph`

```cpp
float atlas::ui::material_style::morph = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0f21f5e4a04da60da97b005e75d550a19c417fdf/libs/ui/include/atlas/ui/material.hpp#L25)

Interpolate rectangle and ellipse distances.

<a name="structatlas_1_1ui_1_1material__style_1a216eb27815587c5a4a9dd6433f0402d3"></a>

### `outline`

```cpp
float atlas::ui::material_style::outline = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0f21f5e4a04da60da97b005e75d550a19c417fdf/libs/ui/include/atlas/ui/material.hpp#L26)

Inner outline width in normalized shape coordinates.

<a name="structatlas_1_1ui_1_1material__style_1a5513d372136d1b359c292c986cee7e02"></a>

### `glow`

```cpp
float atlas::ui::material_style::glow = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0f21f5e4a04da60da97b005e75d550a19c417fdf/libs/ui/include/atlas/ui/material.hpp#L27)

Outside falloff strength.

<a name="structatlas_1_1ui_1_1material__style_1aee58f84fc5ff2a04a83e80b2d6acec1d"></a>

### `reveal`

```cpp
float atlas::ui::material_style::reveal = 1
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0f21f5e4a04da60da97b005e75d550a19c417fdf/libs/ui/include/atlas/ui/material.hpp#L28)

Left-to-right coverage inside the quad.

<a name="structatlas_1_1ui_1_1material__style_1a0e32a7a25636acfc8ef319eba0b6474d"></a>

### `gradient`

```cpp
float atlas::ui::material_style::gradient = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0f21f5e4a04da60da97b005e75d550a19c417fdf/libs/ui/include/atlas/ui/material.hpp#L29)

Darken the bottom of the fill.

<a name="structatlas_1_1ui_1_1material__style_1ae441261cd9fc3e18814278c5a0d24e3b"></a>

### `phase`

```cpp
float atlas::ui::material_style::phase = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0f21f5e4a04da60da97b005e75d550a19c417fdf/libs/ui/include/atlas/ui/material.hpp#L30)

Explicit normalized cosmetic loop time.

<a name="structatlas_1_1ui_1_1material__style_1a8c93f153a94d75dd48166966deb25550"></a>

### `uv_offset`

```cpp
std::array<float, 2> atlas::ui::material_style::uv_offset {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0f21f5e4a04da60da97b005e75d550a19c417fdf/libs/ui/include/atlas/ui/material.hpp#L31)

Signed texture-coordinate offsets.

<a name="structatlas_1_1ui_1_1material__style_1a086abdb049b58c3626c7b9f121ceb365"></a>

### `uv_scale`

```cpp
std::array<float, 2> atlas::ui::material_style::uv_scale {1, 1}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0f21f5e4a04da60da97b005e75d550a19c417fdf/libs/ui/include/atlas/ui/material.hpp#L32)

Texture-coordinate multipliers.

<a name="structatlas_1_1ui_1_1material__style_1aeea36053085bc62b904d1f541b4bf643"></a>

### `unite`

```cpp
float atlas::ui::material_style::unite = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0f21f5e4a04da60da97b005e75d550a19c417fdf/libs/ui/include/atlas/ui/material.hpp#L33)

Blend toward the union of the rectangle and an offset ellipse.

<a name="structatlas_1_1ui_1_1material__style_1a9d4c07b28f7e5e4769cc81b2c4487d3e"></a>

### `shader`

```cpp
std::uint64_t atlas::ui::material_style::shader = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0f21f5e4a04da60da97b005e75d550a19c417fdf/libs/ui/include/atlas/ui/material.hpp#L34)

Resident custom shader key; zero selects the built-in program.

<a name="structatlas_1_1ui_1_1material__style_1ab91563ae6ff2eda741b950f33622dac8"></a>

### `shader_source`

```cpp
std::shared_ptr<const std::string> atlas::ui::material_style::shader_source {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0f21f5e4a04da60da97b005e75d550a19c417fdf/libs/ui/include/atlas/ui/material.hpp#L35)

Immutable stream-resolved HLSL.

## Public Func

<a name="structatlas_1_1ui_1_1material__style_1a423afb3dd6b3c159790f087b89b18ce3"></a>

### `operator==`

```cpp
bool atlas::ui::material_style::operator==(const material_style &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0f21f5e4a04da60da97b005e75d550a19c417fdf/libs/ui/include/atlas/ui/material.hpp#L36)

Compare complete instance data.

