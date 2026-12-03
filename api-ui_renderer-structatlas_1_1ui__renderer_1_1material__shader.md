# atlas::ui_renderer::material_shader

[Library index](library-ui_renderer)

[Source](https://github.com/ocarizr/atlas-ui/blob/55199d0e8ac2eb9d03d0d6c255abffa9973ec81c/libs/ui_renderer/include/atlas/ui_renderer/paint_renderer.hpp#L37)

Prepare one trusted pixel program for a specific material ABI and runtime key.

## Public Attrib

<a name="structatlas_1_1ui__renderer_1_1material__shader_1a3fd220d1ad5f34d5e45fcfb6c3b068d1"></a>

### `key`

```cpp
std::uint64_t atlas::ui_renderer::material_shader::key
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55199d0e8ac2eb9d03d0d6c255abffa9973ec81c/libs/ui_renderer/include/atlas/ui_renderer/paint_renderer.hpp#L39)

Nonzero key copied into paint packets.

<a name="structatlas_1_1ui__renderer_1_1material__shader_1a8d9b8b2f45e93ed027fae76b7b38ce59"></a>

### `kind`

```cpp
ui::material_kind atlas::ui_renderer::material_shader::kind
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55199d0e8ac2eb9d03d0d6c255abffa9973ec81c/libs/ui_renderer/include/atlas/ui_renderer/paint_renderer.hpp#L40)

Select the fixed shape or texture parameter layout.

<a name="structatlas_1_1ui__renderer_1_1material__shader_1ae7a04796693b3b5df105f1864960e179"></a>

### `hlsl`

```cpp
std::string_view atlas::ui_renderer::material_shader::hlsl
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55199d0e8ac2eb9d03d0d6c255abffa9973ec81c/libs/ui_renderer/include/atlas/ui_renderer/paint_renderer.hpp#L41)

Borrowed bytes defining atlas_material(float4, float2).

