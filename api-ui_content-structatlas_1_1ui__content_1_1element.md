# atlas::ui_content::element

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/ui_content/include/atlas/ui_content/document.hpp#L82)

Serializable element data without any live handles or registry identities.

## Public Attrib

<a name="structatlas_1_1ui__content_1_1element_1a4d93e1b0bea24515cbf31929a4c46000"></a>

### `id`

```cpp
std::string atlas::ui_content::element::id
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/ui_content/include/atlas/ui_content/document.hpp#L84)

Unique stable ID in this document.

<a name="structatlas_1_1ui__content_1_1element_1a85363e4b2dbaaa6705ed4a1f87651390"></a>

### `parent`

```cpp
std::string atlas::ui_content::element::parent
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/ui_content/include/atlas/ui_content/document.hpp#L85)

Empty for the single root; otherwise an earlier element.

<a name="structatlas_1_1ui__content_1_1element_1ab80f4a7e677a69ea4d6f21820305d1f4"></a>

### `requested`

```cpp
ui::requested_properties atlas::ui_content::element::requested {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/ui_content/include/atlas/ui_content/document.hpp#L86)

Initial scalar properties.

<a name="structatlas_1_1ui__content_1_1element_1aa27fc7504fa396bae19f6b05c4447781"></a>

### `layout`

```cpp
ui::layout_style atlas::ui_content::element::layout {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/ui_content/include/atlas/ui_content/document.hpp#L87)

Geometry and alignment.

<a name="structatlas_1_1ui__content_1_1element_1a4f9432a228d8f4ac066ba24caca034c5"></a>

### `panel`

```cpp
ui::panel_layout atlas::ui_content::element::panel {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/ui_content/include/atlas/ui_content/document.hpp#L88)

Container policy.

<a name="structatlas_1_1ui__content_1_1element_1a2cf26ad6a3bbaf4434c5e609bdb20b20"></a>

### `visual`

```cpp
ui::visual_style atlas::ui_content::element::visual {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/ui_content/include/atlas/ui_content/document.hpp#L89)

General transform origin.

<a name="structatlas_1_1ui__content_1_1element_1aec5d7eaa8b19e53f30031e03ab172968"></a>

### `paint`

```cpp
ui::paint_style atlas::ui_content::element::paint {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/ui_content/include/atlas/ui_content/document.hpp#L90)

Appearance; transient texture key and sampling must be default.

<a name="structatlas_1_1ui__content_1_1element_1a741962f88abc5e2b7acf999f72bf5b35"></a>

### `texture`

```cpp
std::optional<assets::asset_ref> atlas::ui_content::element::texture
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/ui_content/include/atlas/ui_content/document.hpp#L91)

Persistent image identity.

<a name="structatlas_1_1ui__content_1_1element_1aa4626db666bce757a81b5f85bc1923bb"></a>

### `canvas`

```cpp
std::optional<ui::canvas_slot> atlas::ui_content::element::canvas
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/ui_content/include/atlas/ui_content/document.hpp#L92)

Canvas-owned child metadata.

<a name="structatlas_1_1ui__content_1_1element_1aa04ab337dbb0b1419835c8802b635d4f"></a>

### `stack`

```cpp
std::optional<ui::stack_slot> atlas::ui_content::element::stack
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/ui_content/include/atlas/ui_content/document.hpp#L93)

Stack-owned child metadata.

<a name="structatlas_1_1ui__content_1_1element_1a38808c284759492ec26669e10828eafa"></a>

### `horizontal`

```cpp
std::optional<sibling_boundary> atlas::ui_content::element::horizontal
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/ui_content/include/atlas/ui_content/document.hpp#L94)

Horizontal sibling constraint.

<a name="structatlas_1_1ui__content_1_1element_1a0a2ece3de4496df792e177d9c9afe796"></a>

### `vertical`

```cpp
std::optional<sibling_boundary> atlas::ui_content::element::vertical
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/ui_content/include/atlas/ui_content/document.hpp#L95)

Vertical sibling constraint.

<a name="structatlas_1_1ui__content_1_1element_1ab8562416429db49848fe0dc9d467dd77"></a>

### `interaction`

```cpp
std::optional<ui::interaction_options> atlas::ui_content::element::interaction
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/ui_content/include/atlas/ui_content/document.hpp#L96)

Explicit routing policy.

<a name="structatlas_1_1ui__content_1_1element_1af99b7b0cc2d07a0a4eaf33cafec523dc"></a>

### `properties`

```cpp
std::vector<property_binding> atlas::ui_content::element::properties
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/ui_content/include/atlas/ui_content/document.hpp#L97)

Ordered declarations.

<a name="structatlas_1_1ui__content_1_1element_1a98b74b518cd4a6b1edc9dabe1890d2ce"></a>

### `actions`

```cpp
std::vector<action_binding> atlas::ui_content::element::actions
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/ui_content/include/atlas/ui_content/document.hpp#L98)

Ordered action routes.

<a name="structatlas_1_1ui__content_1_1element_1a98938eb0924e089eecf63c2742863aff"></a>

### `script`

```cpp
std::optional<behavior> atlas::ui_content::element::script
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/ui_content/include/atlas/ui_content/document.hpp#L99)

At most one behavior instance per element.

<a name="structatlas_1_1ui__content_1_1element_1a4fca7d934953d478dfe507513c351a59"></a>

### `caption`

```cpp
std::string atlas::ui_content::element::caption {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/ui_content/include/atlas/ui_content/document.hpp#L100)

Optional authored text for a host's label presentation.

<a name="structatlas_1_1ui__content_1_1element_1a90d06b3f6d2efa98cfd9446d2a22ce91"></a>

### `material`

```cpp
std::optional<assets::asset_ref> atlas::ui_content::element::material {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/ui_content/include/atlas/ui_content/document.hpp#L101)

Persistent material template or override.

<a name="structatlas_1_1ui__content_1_1element_1a74ebbd3a7964d46e318c90330eff06d4"></a>

### `events`

```cpp
std::vector<event_action> atlas::ui_content::element::events {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/ui_content/include/atlas/ui_content/document.hpp#L102)

Editor-authored semantic action bindings.

<a name="structatlas_1_1ui__content_1_1element_1ad4d251396ebb350321b860a3787a087a"></a>

### `scrollbar`

```cpp
std::optional<scrollbar_link> atlas::ui_content::element::scrollbar {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/ui_content/include/atlas/ui_content/document.hpp#L103)

Sparse authored chrome behavior.

<a name="structatlas_1_1ui__content_1_1element_1ae7af5a99468ede43acfc229ee2f9f95b"></a>

### `grid`

```cpp
std::optional<ui::grid_slot> atlas::ui_content::element::grid {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/ui_content/include/atlas/ui_content/document.hpp#L104)

Grid-owned explicit coordinates or automatic spans.

