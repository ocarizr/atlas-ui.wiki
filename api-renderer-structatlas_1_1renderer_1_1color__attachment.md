# atlas::renderer::color_attachment

[Library index](library-renderer)

[Source](https://github.com/ocarizr/atlas-ui/blob/c6a838579bc8c324c6244569709a9af35c1ca65a/libs/renderer/include/atlas/renderer/passes.hpp#L104)

Single RGBA8 color attachment with explicit load/store semantics.

## Public Attrib

<a name="structatlas_1_1renderer_1_1color__attachment_1a74d10368aa7c97dec0a89541889864e7"></a>

### `target`

```cpp
texture_handle atlas::renderer::color_attachment::target
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c6a838579bc8c324c6244569709a9af35c1ca65a/libs/renderer/include/atlas/renderer/passes.hpp#L106)

Must have color_target role.

<a name="structatlas_1_1renderer_1_1color__attachment_1a62616cf8809c209d6ce00ee2d7438e3d"></a>

### `load`

```cpp
load_action atlas::renderer::color_attachment::load = load_action::clear
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c6a838579bc8c324c6244569709a9af35c1ca65a/libs/renderer/include/atlas/renderer/passes.hpp#L107)

Initialization policy.

<a name="structatlas_1_1renderer_1_1color__attachment_1aa25e8dd51f566e31a537fa7f48cad243"></a>

### `clear_color`

```cpp
std::array<float, 4> atlas::renderer::color_attachment::clear_color {0, 0, 0, 1}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c6a838579bc8c324c6244569709a9af35c1ca65a/libs/renderer/include/atlas/renderer/passes.hpp#L108)

Finite normalized RGBA.

<a name="structatlas_1_1renderer_1_1color__attachment_1a252a6be04ecf8f74ec55d46387cc5396"></a>

### `store`

```cpp
store_action atlas::renderer::color_attachment::store = store_action::store
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c6a838579bc8c324c6244569709a9af35c1ca65a/libs/renderer/include/atlas/renderer/passes.hpp#L109)

Visibility to subsequent passes.

