# atlas::ui_renderer::paint_list

[Library index](library-ui_renderer)

[Source](https://github.com/ocarizr/atlas-ui/blob/08b97cdc16491ed4afc724ad82df3592e14eb799/libs/ui_renderer/include/atlas/ui_renderer/paint_renderer.hpp#L29)

Borrow an ordered list combining regular UI geometry and externally prepared quads.

## Public Attrib

<a name="structatlas_1_1ui__renderer_1_1paint__list_1a8cfcce8b4fa0d817edd22ee928f6b266"></a>

### `viewport`

```cpp
ui::layout_rect atlas::ui_renderer::paint_list::viewport
```

[Source](https://github.com/ocarizr/atlas-ui/blob/08b97cdc16491ed4afc724ad82df3592e14eb799/libs/ui_renderer/include/atlas/ui_renderer/paint_renderer.hpp#L31)

Logical projection and clip extent.

<a name="structatlas_1_1ui__renderer_1_1paint__list_1a57e9fc246eb75f64e36ae05287a957ec"></a>

### `quads`

```cpp
std::span<const ui::paint_quad> atlas::ui_renderer::paint_list::quads
```

[Source](https://github.com/ocarizr/atlas-ui/blob/08b97cdc16491ed4afc724ad82df3592e14eb799/libs/ui_renderer/include/atlas/ui_renderer/paint_renderer.hpp#L32)

Back-to-front painter order.

<a name="structatlas_1_1ui__renderer_1_1paint__list_1ae2d67bbd39258447ccd3438eef97b9f1"></a>

### `cosmetic_phase`

```cpp
float atlas::ui_renderer::paint_list::cosmetic_phase = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/08b97cdc16491ed4afc724ad82df3592e14eb799/libs/ui_renderer/include/atlas/ui_renderer/paint_renderer.hpp#L33)

Shared loop phase supplied by the owner in [0, 1].

