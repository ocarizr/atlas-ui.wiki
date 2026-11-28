# atlas::ui_content::prepared_view

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/3ff503657db45a632a74d94c4ef3697e2b4a71ed/libs/ui_content/include/atlas/ui_content/prepared.hpp#L33)

Typed intermediate representation independent of XML and backing storage.

## Public Attrib

<a name="structatlas_1_1ui__content_1_1prepared__view_1aaef32d2bcfe6023d2be46efdfa451bc3"></a>

### `source`

```cpp
assets::asset_ref atlas::ui_content::prepared_view::source
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3ff503657db45a632a74d94c4ef3697e2b4a71ed/libs/ui_content/include/atlas/ui_content/prepared.hpp#L35)

Original UI asset identity.

<a name="structatlas_1_1ui__content_1_1prepared__view_1a765809cbf2f835b285efe27d7a406d19"></a>

### `view`

```cpp
document atlas::ui_content::prepared_view::view
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3ff503657db45a632a74d94c4ef3697e2b4a71ed/libs/ui_content/include/atlas/ui_content/prepared.hpp#L36)

Ordered view authoring data.

<a name="structatlas_1_1ui__content_1_1prepared__view_1a07edc3c114cb27aacec1d486d5eaaeae"></a>

### `dependencies`

```cpp
std::vector<prepared_dependency> atlas::ui_content::prepared_view::dependencies
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3ff503657db45a632a74d94c4ef3697e2b4a71ed/libs/ui_content/include/atlas/ui_content/prepared.hpp#L37)

Sorted closure including the view itself.

<a name="structatlas_1_1ui__content_1_1prepared__view_1a9781fe92f9a79d7d03cf399c3af961c8"></a>

### `materials`

```cpp
std::vector<prepared_material_record> atlas::ui_content::prepared_view::materials
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3ff503657db45a632a74d94c4ef3697e2b4a71ed/libs/ui_content/include/atlas/ui_content/prepared.hpp#L38)

Sorted transitive material descriptors.

<a name="structatlas_1_1ui__content_1_1prepared__view_1a698b444bbddfe35bc2641a53681b4bc1"></a>

### `models`

```cpp
std::vector<prepared_model_record> atlas::ui_content::prepared_view::models
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3ff503657db45a632a74d94c4ef3697e2b4a71ed/libs/ui_content/include/atlas/ui_content/prepared.hpp#L39)

Sorted unique ViewModel definitions.

