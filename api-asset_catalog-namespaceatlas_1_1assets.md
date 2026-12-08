# atlas::assets

[Library index](library-asset_catalog)

[Source](https://github.com/ocarizr/atlas-ui/blob/87301eb9205a6df3c701fc28b7ca20de97e474cf/libs/asset_catalog/include/atlas/assets/catalog.hpp#L15)



- [atlas::assets::namespace_id](api-asset_catalog-structatlas_1_1assets_1_1namespace__id)

- [atlas::assets::asset_id](api-asset_catalog-structatlas_1_1assets_1_1asset__id)

- [atlas::assets::asset_ref](api-asset_catalog-structatlas_1_1assets_1_1asset__ref)

- [atlas::assets::source_locator](api-asset_catalog-structatlas_1_1assets_1_1source__locator)

- [atlas::assets::derived_product](api-asset_catalog-structatlas_1_1assets_1_1derived__product)

- [atlas::assets::asset_record](api-asset_catalog-structatlas_1_1assets_1_1asset__record)

- [atlas::assets::catalog_document](api-asset_catalog-structatlas_1_1assets_1_1catalog__document)

- [atlas::assets::asset_info](api-asset_catalog-structatlas_1_1assets_1_1asset__info)

- [atlas::assets::catalog](api-asset_catalog-classatlas_1_1assets_1_1catalog)

- [atlas::assets::xml_source](api-asset_catalog-structatlas_1_1assets_1_1xml__source)

## Enum

<a name="catalog_8hpp_1a071c9a7701043dfd8708035dc33a511f"></a>

### `asset_type`

```cpp
asset_type
```

[Source](https://github.com/ocarizr/atlas-ui/blob/87301eb9205a6df3c701fc28b7ca20de97e474cf/libs/asset_catalog/include/atlas/assets/catalog.hpp#L42)

Stable v1 type vocabulary persisted using lowercase names.

<a name="catalog_8hpp_1a071c9a7701043dfd8708035dc33a511fa7d5c009e4eb8bbc78647caeca308e61b"></a>

#### `ui`

Authored UI document.

<a name="catalog_8hpp_1a071c9a7701043dfd8708035dc33a511fa79d287c9fab11e08e732959ae407f381"></a>

#### `view_model`

ViewModel document.

<a name="catalog_8hpp_1a071c9a7701043dfd8708035dc33a511facff5497121104c2b8e0cb41ed2083a9b"></a>

#### `flow`

Menu flow document.

<a name="catalog_8hpp_1a071c9a7701043dfd8708035dc33a511fa3205c0ded576131ea255ad2bd38b0fb2"></a>

#### `script`

Behavior source or module.

<a name="catalog_8hpp_1a071c9a7701043dfd8708035dc33a511fa6d788fcb39cecfd54da7b065a8b75d1a"></a>

#### `texture`

Image or texture resource.

<a name="catalog_8hpp_1a071c9a7701043dfd8708035dc33a511fa842e3e5fe6c1b834705abd4bcb213342"></a>

#### `shader`

Shader source or bytecode.

<a name="catalog_8hpp_1a071c9a7701043dfd8708035dc33a511faeec34d804c9ce6c89cff596be555e6a4"></a>

#### `material`

Material document.

<a name="catalog_8hpp_1a071c9a7701043dfd8708035dc33a511fa421b47ffd946ca083b65cd668c6b17e6"></a>

#### `video`

Video resource.

<a name="catalog_8hpp_1a071c9a7701043dfd8708035dc33a511faa5ca0b5894324f8bb54bb9fffad29d1e"></a>

#### `audio`

Audio resource.

<a name="catalog_8hpp_1a071c9a7701043dfd8708035dc33a511fa0662a73e1733968abaea58a21d0e7d99"></a>

#### `localization`

Localization data.

<a name="catalog_8hpp_1a071c9a7701043dfd8708035dc33a511fa8d6ab84ca2af9fccd4e4048694176ebf"></a>

#### `menu`

Top-level authored menu presentation.

<a name="catalog_8hpp_1a071c9a7701043dfd8708035dc33a511fa7662837116dd5f902c5934e710b051c4"></a>

#### `submenu`

Content mounted in a menu-owned region.

<a name="catalog_8hpp_1a071c9a7701043dfd8708035dc33a511fa8eff3617002e9a854b9704717f35f7aa"></a>

#### `popup`

Overlay presentation with input and dismissal policy.

<a name="catalog_8hpp_1a071c9a7701043dfd8708035dc33a511fa9d2b1ad5bbc16c44d49116dc213c53f2"></a>

#### `widget`

Reusable UI composition, not a Flow destination.

<a name="catalog_8hpp_1a071c9a7701043dfd8708035dc33a511fa5ca5a8d02077b7f6a0da48bda450f755"></a>

#### `palette`

Complete semantic color palette.

## Func

<a name="catalog_8hpp_1a54903e1ab5c8874f0ea54871688852d0"></a>

### `parse_namespace`

```cpp
namespace_id atlas::assets::parse_namespace(std::string_view text)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/87301eb9205a6df3c701fc28b7ca20de97e474cf/libs/asset_catalog/include/atlas/assets/catalog.hpp#L33)

Parse exactly 32 lowercase hexadecimal digits for a nonzero namespace.

<a name="catalog_8hpp_1a28120f4256c300d0f7be26077afc6a65"></a>

### `format_namespace`

```cpp
std::string atlas::assets::format_namespace(namespace_id id)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/87301eb9205a6df3c701fc28b7ca20de97e474cf/libs/asset_catalog/include/atlas/assets/catalog.hpp#L35)

Serialize a namespace to its canonical lowercase hexadecimal form.

<a name="catalog_8hpp_1ad6e749c104d3f5ff6ed1afaa21aa8146"></a>

### `parse_id`

```cpp
asset_id atlas::assets::parse_id(std::string_view text)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/87301eb9205a6df3c701fc28b7ca20de97e474cf/libs/asset_catalog/include/atlas/assets/catalog.hpp#L37)

Parse a namespace, colon and 16 lowercase hexadecimal digits for the ordinal.

<a name="catalog_8hpp_1aa486bd1dc6ba38d491a309dd3bc0e250"></a>

### `format_id`

```cpp
std::string atlas::assets::format_id(asset_id id)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/87301eb9205a6df3c701fc28b7ca20de97e474cf/libs/asset_catalog/include/atlas/assets/catalog.hpp#L39)

Serialize a valid persistent identity independently of any path or revision.

<a name="catalog_8hpp_1a4c0c109f6c075715c55beb59e09cc0b3"></a>

### `is_ui`

```cpp
bool atlas::assets::is_ui(asset_type type) noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/87301eb9205a6df3c701fc28b7ca20de97e474cf/libs/asset_catalog/include/atlas/assets/catalog.hpp#L62)

Recognize legacy UI and explicit presentation assets without treating media as UI.

<a name="catalog_8hpp_1a7c5ad8adc1a337f2cf5f6f5d28dc211d"></a>

### `parse_type`

```cpp
asset_type atlas::assets::parse_type(std::string_view name)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/87301eb9205a6df3c701fc28b7ca20de97e474cf/libs/asset_catalog/include/atlas/assets/catalog.hpp#L65)

Read the exact v1 serialized name of a recognized asset type.

<a name="catalog_8hpp_1a3ce57b5955ac819b05e28525e6ced26c"></a>

### `format_type`

```cpp
std::string_view atlas::assets::format_type(asset_type type)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/87301eb9205a6df3c701fc28b7ca20de97e474cf/libs/asset_catalog/include/atlas/assets/catalog.hpp#L67)

Obtain the exact v1 name; unknown enumeration values are rejected.

<a name="catalog_8hpp_1a2f11739bb6f2867a5c8dfed99748327e"></a>

### `allocate_id`

```cpp
asset_id atlas::assets::allocate_id(catalog_document &draft)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/87301eb9205a6df3c701fc28b7ca20de97e474cf/libs/asset_catalog/include/atlas/assets/catalog.hpp#L119)

Allocate a fresh identity and advance the watermark without adding a record.

<a name="catalog_8hpp_1a58ed991f9dfcaa0bed5f144fa403d4e6"></a>

### `read_xml`

```cpp
catalog atlas::assets::read_xml(xml_source source, const diagnostics::services &sinks={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/87301eb9205a6df3c701fc28b7ca20de97e474cf/libs/asset_catalog/include/atlas/assets/catalog.hpp#L154)

Parse strict versioned XML from bytes acquired by the composition root.

<a name="catalog_8hpp_1ad87214b08c18f9d470ef42480fcafdbc"></a>

### `write_xml`

```cpp
std::string atlas::assets::write_xml(const catalog &snapshot, const diagnostics::services &sinks={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/87301eb9205a6df3c701fc28b7ca20de97e474cf/libs/asset_catalog/include/atlas/assets/catalog.hpp#L156)

Produce deterministic canonical v1 XML; persistence is owned by the caller.

