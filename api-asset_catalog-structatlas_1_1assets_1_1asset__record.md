# atlas::assets::asset_record

[Library index](library-asset_catalog)

[Source](https://github.com/ocarizr/atlas-ui/blob/08b97cdc16491ed4afc724ad82df3592e14eb799/libs/asset_catalog/include/atlas/assets/catalog.hpp#L94)

Central authoring metadata for one asset generation.

## Public Attrib

<a name="structatlas_1_1assets_1_1asset__record_1ae1c345243de3078d595ae1753bc2e248"></a>

### `reference`

```cpp
asset_ref atlas::assets::asset_record::reference
```

[Source](https://github.com/ocarizr/atlas-ui/blob/08b97cdc16491ed4afc724ad82df3592e14eb799/libs/asset_catalog/include/atlas/assets/catalog.hpp#L96)

Persistent typed reference.

<a name="structatlas_1_1assets_1_1asset__record_1a844deb81c0d8b83bb09b541c89568274"></a>

### `source`

```cpp
source_locator atlas::assets::asset_record::source
```

[Source](https://github.com/ocarizr/atlas-ui/blob/08b97cdc16491ed4afc724ad82df3592e14eb799/libs/asset_catalog/include/atlas/assets/catalog.hpp#L97)

Project-relative source locator.

<a name="structatlas_1_1assets_1_1asset__record_1afe160b4e05bf944dd7f120bc3f9d582c"></a>

### `revision`

```cpp
std::uint64_t atlas::assets::asset_record::revision {1}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/08b97cdc16491ed4afc724ad82df3592e14eb799/libs/asset_catalog/include/atlas/assets/catalog.hpp#L98)

Advance on changed content or import settings.

<a name="structatlas_1_1assets_1_1asset__record_1a215b7872334b53a17aba00d9f1be2360"></a>

### `byte_size`

```cpp
std::uint64_t atlas::assets::asset_record::byte_size {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/08b97cdc16491ed4afc724ad82df3592e14eb799/libs/asset_catalog/include/atlas/assets/catalog.hpp#L99)

Exact logical extent of this source revision.

<a name="structatlas_1_1assets_1_1asset__record_1ad82913ce3a70fc61b8a0acee9a8dc1d0"></a>

### `importer`

```cpp
std::string atlas::assets::asset_record::importer {"raw"}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/08b97cdc16491ed4afc724ad82df3592e14eb799/libs/asset_catalog/include/atlas/assets/catalog.hpp#L100)

Stable importer vocabulary key.

<a name="structatlas_1_1assets_1_1asset__record_1acf7ba09b3b6bcc78d767117da86b1032"></a>

### `importer_version`

```cpp
std::uint32_t atlas::assets::asset_record::importer_version {1}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/08b97cdc16491ed4afc724ad82df3592e14eb799/libs/asset_catalog/include/atlas/assets/catalog.hpp#L101)

Importer implementation version.

<a name="structatlas_1_1assets_1_1asset__record_1a481ba9a8f69d732d1f4cdc295fb5d171"></a>

### `settings_version`

```cpp
std::uint32_t atlas::assets::asset_record::settings_version {1}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/08b97cdc16491ed4afc724ad82df3592e14eb799/libs/asset_catalog/include/atlas/assets/catalog.hpp#L102)

Version of the importer settings contract.

<a name="structatlas_1_1assets_1_1asset__record_1a266a50a4c3683b7e657a10a51e2b39e5"></a>

### `dependencies`

```cpp
std::vector<asset_ref> atlas::assets::asset_record::dependencies {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/08b97cdc16491ed4afc724ad82df3592e14eb799/libs/asset_catalog/include/atlas/assets/catalog.hpp#L103)

Required, typed dependency edges.

<a name="structatlas_1_1assets_1_1asset__record_1a44b9176886ef742894290d031d6634c7"></a>

### `products`

```cpp
std::vector<derived_product> atlas::assets::asset_record::products {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/08b97cdc16491ed4afc724ad82df3592e14eb799/libs/asset_catalog/include/atlas/assets/catalog.hpp#L104)

Named derived asset links.

<a name="structatlas_1_1assets_1_1asset__record_1accbf46d3ba25eed7de8b440bbf3878de"></a>

### `source_hash`

```cpp
std::string atlas::assets::asset_record::source_hash {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/08b97cdc16491ed4afc724ad82df3592e14eb799/libs/asset_catalog/include/atlas/assets/catalog.hpp#L105)

Optional 64-digit lowercase SHA-256 for source change detection.

## Public Func

<a name="structatlas_1_1assets_1_1asset__record_1acef4d5915c698bc3a3185b964efd2b10"></a>

### `operator==`

```cpp
bool atlas::assets::asset_record::operator==(const asset_record &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/08b97cdc16491ed4afc724ad82df3592e14eb799/libs/asset_catalog/include/atlas/assets/catalog.hpp#L106)

Exact metadata comparison.

