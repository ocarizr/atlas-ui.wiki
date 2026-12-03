# atlas::assets::catalog_document

[Library index](library-asset_catalog)

[Source](https://github.com/ocarizr/atlas-ui/blob/55199d0e8ac2eb9d03d0d6c255abffa9973ec81c/libs/asset_catalog/include/atlas/assets/catalog.hpp#L110)

Editable central document; compile validates the entire candidate before publication.

## Public Attrib

<a name="structatlas_1_1assets_1_1catalog__document_1ae67052e75274346f049c298aa35c6c94"></a>

### `space`

```cpp
namespace_id atlas::assets::catalog_document::space
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55199d0e8ac2eb9d03d0d6c255abffa9973ec81c/libs/asset_catalog/include/atlas/assets/catalog.hpp#L112)

Namespace of every owned record.

<a name="structatlas_1_1assets_1_1catalog__document_1a63112a51d563c26a93d26f0398b981ed"></a>

### `next_local`

```cpp
std::uint64_t atlas::assets::catalog_document::next_local {1}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55199d0e8ac2eb9d03d0d6c255abffa9973ec81c/libs/asset_catalog/include/atlas/assets/catalog.hpp#L113)

Monotonic allocation watermark, persisted through deletion.

<a name="structatlas_1_1assets_1_1catalog__document_1af3b1500388d691e60f8532cf544dc605"></a>

### `records`

```cpp
std::vector<asset_record> atlas::assets::catalog_document::records {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55199d0e8ac2eb9d03d0d6c255abffa9973ec81c/libs/asset_catalog/include/atlas/assets/catalog.hpp#L114)

Untrusted authored metadata before compilation.

## Public Func

<a name="structatlas_1_1assets_1_1catalog__document_1a63c20fccf8a8b08db0d0860913bfc8f6"></a>

### `operator==`

```cpp
bool atlas::assets::catalog_document::operator==(const catalog_document &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55199d0e8ac2eb9d03d0d6c255abffa9973ec81c/libs/asset_catalog/include/atlas/assets/catalog.hpp#L115)

Exact metadata comparison.

