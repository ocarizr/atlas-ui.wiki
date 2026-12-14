# atlas::assets::catalog

[Library index](library-asset_catalog)

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/asset_catalog/include/atlas/assets/catalog.hpp#L130)

Immutable, shared snapshot with allocation-free typed lookups.

## Public Static Func

<a name="classatlas_1_1assets_1_1catalog_1a3af1542dea109883b2d04546f4b2ef0d"></a>

### `compile`

```cpp
static catalog atlas::assets::catalog::compile(catalog_document draft, const diagnostics::services &sinks={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/asset_catalog/include/atlas/assets/catalog.hpp#L134)

Validate bounds, locators, identities and graph integrity before creating a snapshot.

## Public Func

<a name="classatlas_1_1assets_1_1catalog_1a4d8b66f872dd51c76fa96edecf98e1bc"></a>

### `resolve`

```cpp
asset_info atlas::assets::catalog::resolve(asset_ref reference) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/asset_catalog/include/atlas/assets/catalog.hpp#L137)

Resolve a typed reference or report the missing ID or mismatched type.

<a name="classatlas_1_1assets_1_1catalog_1a0557027775fa1522f9fa52e59f03545c"></a>

### `document`

```cpp
const catalog_document & atlas::assets::catalog::document() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/asset_catalog/include/atlas/assets/catalog.hpp#L139)

Borrow immutable sorted metadata for authoring, serialization or mount preparation.

