# atlas::ui_content::material_edit

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/ui_content/include/atlas/ui_content/material.hpp#L31)

Sparse shared-template authoring state, including incomplete sampled materials.

## Public Attrib

<a name="structatlas_1_1ui__content_1_1material__edit_1a99ba5d38ce1e500d9b0144f2fe97dc0d"></a>

### `kind`

```cpp
ui::material_kind atlas::ui_content::material_edit::kind = ui::material_kind::texture
```

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/ui_content/include/atlas/ui_content/material.hpp#L33)

Fixed pixel binding family.

<a name="structatlas_1_1ui__content_1_1material__edit_1a0b58c479c1196fe619f3d103045773db"></a>

### `shader`

```cpp
std::optional<assets::asset_ref> atlas::ui_content::material_edit::shader {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/ui_content/include/atlas/ui_content/material.hpp#L34)

Absence selects the built-in shader.

<a name="structatlas_1_1ui__content_1_1material__edit_1ab276ad2316b09abde0440d31abe10fcf"></a>

### `texture`

```cpp
std::optional<assets::asset_ref> atlas::ui_content::material_edit::texture {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/ui_content/include/atlas/ui_content/material.hpp#L35)

Required before a sampled template can publish.

<a name="structatlas_1_1ui__content_1_1material__edit_1ab0a578517e8abf5a748e9c1025b85ee7"></a>

### `parameters`

```cpp
std::vector<ui::material_override> atlas::ui_content::material_edit::parameters {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/ui_content/include/atlas/ui_content/material.hpp#L36)

Explicit assignments, including defaults.

