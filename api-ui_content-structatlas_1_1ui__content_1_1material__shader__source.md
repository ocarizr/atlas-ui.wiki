# atlas::ui_content::material_shader_source

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/08b97cdc16491ed4afc724ad82df3592e14eb799/libs/ui_content/include/atlas/ui_content/material.hpp#L46)

Owned shader payload suitable for passing to the graphics coordinator.

## Public Attrib

<a name="structatlas_1_1ui__content_1_1material__shader__source_1aa903488fce6c644ec9848c57f45f13b7"></a>

### `key`

```cpp
std::uint64_t atlas::ui_content::material_shader_source::key = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/08b97cdc16491ed4afc724ad82df3592e14eb799/libs/ui_content/include/atlas/ui_content/material.hpp#L48)

Runtime binding key copied into immutable paint packets.

<a name="structatlas_1_1ui__content_1_1material__shader__source_1a66d96af6edad43d0f95644e0962182a5"></a>

### `kind`

```cpp
ui::material_kind atlas::ui_content::material_shader_source::kind = ui::material_kind::texture
```

[Source](https://github.com/ocarizr/atlas-ui/blob/08b97cdc16491ed4afc724ad82df3592e14eb799/libs/ui_content/include/atlas/ui_content/material.hpp#L49)

Texture or shape pixel ABI.

<a name="structatlas_1_1ui__content_1_1material__shader__source_1adb9e7846418235f787cbaa789ad31a19"></a>

### `hlsl`

```cpp
std::string atlas::ui_content::material_shader_source::hlsl
```

[Source](https://github.com/ocarizr/atlas-ui/blob/08b97cdc16491ed4afc724ad82df3592e14eb799/libs/ui_content/include/atlas/ui_content/material.hpp#L50)

Trusted UTF-8 source acquired through the typed streamer.

