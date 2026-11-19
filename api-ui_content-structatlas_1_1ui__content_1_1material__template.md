# atlas::ui_content::material_template

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/e86d2fec07591a74f96877ea09c988f912fe7fa1/libs/ui_content/include/atlas/ui_content/material.hpp#L12)

Directly usable shader pairing and defaults shared by many elements.

## Public Attrib

<a name="structatlas_1_1ui__content_1_1material__template_1a63dfdac424d3ef703ed17458179c9615"></a>

### `defaults`

```cpp
ui::material_style atlas::ui_content::material_template::defaults {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e86d2fec07591a74f96877ea09c988f912fe7fa1/libs/ui_content/include/atlas/ui_content/material.hpp#L14)

Typed scalar and vector channels in the fixed UI ABI.

<a name="structatlas_1_1ui__content_1_1material__template_1ac37d7f3e29d80f896887656b9ea9a87c"></a>

### `shader`

```cpp
std::optional<assets::asset_ref> atlas::ui_content::material_template::shader {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e86d2fec07591a74f96877ea09c988f912fe7fa1/libs/ui_content/include/atlas/ui_content/material.hpp#L16)

Optional custom HLSL; absence selects the builtin.

<a name="structatlas_1_1ui__content_1_1material__template_1a7c0eb70425b3a9616a32a6365fddfeff"></a>

### `texture`

```cpp
std::optional<assets::asset_ref> atlas::ui_content::material_template::texture {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e86d2fec07591a74f96877ea09c988f912fe7fa1/libs/ui_content/include/atlas/ui_content/material.hpp#L17)

Required image default for the texture program.

