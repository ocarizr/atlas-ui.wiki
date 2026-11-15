# atlas::assets::catalog_document

[Library index](library-asset_catalog)

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/asset_catalog/include/atlas/assets/catalog.hpp#L101)

Editable central document; compile validates the entire candidate before publication.

## Public Attrib

<a name="structatlas_1_1assets_1_1catalog__document_1ae67052e75274346f049c298aa35c6c94"></a>

### `space`

```cpp
namespace_id atlas::assets::catalog_document::space
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/asset_catalog/include/atlas/assets/catalog.hpp#L103)

Namespace of every owned record.

<a name="structatlas_1_1assets_1_1catalog__document_1a63112a51d563c26a93d26f0398b981ed"></a>

### `next_local`

```cpp
std::uint64_t atlas::assets::catalog_document::next_local {1}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/asset_catalog/include/atlas/assets/catalog.hpp#L104)

Monotonic allocation watermark, persisted through deletion.

<a name="structatlas_1_1assets_1_1catalog__document_1af3b1500388d691e60f8532cf544dc605"></a>

### `records`

```cpp
std::vector<asset_record> atlas::assets::catalog_document::records {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/asset_catalog/include/atlas/assets/catalog.hpp#L105)

Untrusted authored metadata before compilation.

## Public Func

<a name="structatlas_1_1assets_1_1catalog__document_1a63c20fccf8a8b08db0d0860913bfc8f6"></a>

### `operator==`

```cpp
bool atlas::assets::catalog_document::operator==(const catalog_document &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/asset_catalog/include/atlas/assets/catalog.hpp#L106)

Exact metadata comparison.

