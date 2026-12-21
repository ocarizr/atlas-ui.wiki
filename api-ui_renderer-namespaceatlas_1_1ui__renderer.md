# atlas::ui_renderer

[Library index](library-ui_renderer)

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/ui_renderer/include/atlas/ui_renderer/paint_renderer.hpp#L10)



- [atlas::ui_renderer::frame_payload](api-ui_renderer-classatlas_1_1ui__renderer_1_1frame__payload)

- [atlas::ui_renderer::texture_binding](api-ui_renderer-structatlas_1_1ui__renderer_1_1texture__binding)

- [atlas::ui_renderer::paint_list](api-ui_renderer-structatlas_1_1ui__renderer_1_1paint__list)

- [atlas::ui_renderer::material_shader](api-ui_renderer-structatlas_1_1ui__renderer_1_1material__shader)

- [atlas::ui_renderer::material_parameter](api-ui_renderer-structatlas_1_1ui__renderer_1_1material__parameter)

- [atlas::ui_renderer::paint_renderer](api-ui_renderer-classatlas_1_1ui__renderer_1_1paint__renderer)

## Typedef

<a name="paint__renderer_8hpp_1ab2fe87e6e1e195116e34fc106131e939"></a>

### `paint_frames`

```cpp
using atlas::ui_renderer::paint_frames = render_host::frame_channel<frame_payload>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/ui_renderer/include/atlas/ui_renderer/paint_renderer.hpp#L22)

Immutable paint handoff.

## Func

<a name="paint__renderer_8hpp_1a98c9db82f1ab2b61b299debec28cceab"></a>

### `reflect_material_parameters`

```cpp
std::vector< material_parameter > atlas::ui_renderer::reflect_material_parameters(material_shader source)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/ui_renderer/include/atlas/ui_renderer/paint_renderer.hpp#L54)

Return the float parameters that occupy writable lanes of the selected UI material ABI.

