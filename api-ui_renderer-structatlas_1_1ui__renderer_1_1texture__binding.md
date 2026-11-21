# atlas::ui_renderer::texture_binding

[Library index](library-ui_renderer)

[Source](https://github.com/ocarizr/atlas-ui/blob/b661158bfe7bf61b47b2c0bb216a7e8f5484227f/libs/ui_renderer/include/atlas/ui_renderer/paint_renderer.hpp#L22)

Consumer owns texture/view lifetime until submission; renderer then fence-retains it.

## Public Attrib

<a name="structatlas_1_1ui__renderer_1_1texture__binding_1a11199737d011f3ce9c8c2cda0bfce143"></a>

### `key`

```cpp
std::uint64_t atlas::ui_renderer::texture_binding::key
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b661158bfe7bf61b47b2c0bb216a7e8f5484227f/libs/ui_renderer/include/atlas/ui_renderer/paint_renderer.hpp#L24)

Positive application-assigned key from paint_style.

<a name="structatlas_1_1ui__renderer_1_1texture__binding_1ac0574e0cd70ab1693ebf187bb7b589d9"></a>

### `view`

```cpp
renderer::descriptor_handle atlas::ui_renderer::texture_binding::view
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b661158bfe7bf61b47b2c0bb216a7e8f5484227f/libs/ui_renderer/include/atlas/ui_renderer/paint_renderer.hpp#L25)

Resident store-local SRV; never loaded here.

