# atlas::ui_content::material_instance

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/c056c15da6ff429c2c5440b9b7c175d3a123aa7f/libs/ui_content/include/atlas/ui_content/material.hpp#L21)

Inherit directly from one template and replace only fields explicitly authored.

## Public Attrib

<a name="structatlas_1_1ui__content_1_1material__instance_1a999a64d145e55e6dbcdbce23b015f369"></a>

### `source`

```cpp
assets::asset_ref atlas::ui_content::material_instance::source
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c056c15da6ff429c2c5440b9b7c175d3a123aa7f/libs/ui_content/include/atlas/ui_content/material.hpp#L23)

A material template, never another override.

<a name="structatlas_1_1ui__content_1_1material__instance_1a04d3ea95e5e1af8c5d801378ec7e3b35"></a>

### `parameters`

```cpp
std::vector<ui::material_override> atlas::ui_content::material_instance::parameters
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c056c15da6ff429c2c5440b9b7c175d3a123aa7f/libs/ui_content/include/atlas/ui_content/material.hpp#L24)

Explicit slot replacements.

<a name="structatlas_1_1ui__content_1_1material__instance_1a84f133e949c96db14414b29d51d9e75e"></a>

### `texture`

```cpp
std::optional<assets::asset_ref> atlas::ui_content::material_instance::texture
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c056c15da6ff429c2c5440b9b7c175d3a123aa7f/libs/ui_content/include/atlas/ui_content/material.hpp#L25)

Optional replacement of the default image.

