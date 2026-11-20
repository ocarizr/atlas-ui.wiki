# atlas::assets::asset_id

[Library index](library-asset_catalog)

[Source](https://github.com/ocarizr/atlas-ui/blob/6f501187ce6b1972547d828204dc906766353e04/libs/asset_catalog/include/atlas/assets/catalog.hpp#L25)

Persistent identity independent of storage location, type, revision and residency.

## Public Attrib

<a name="structatlas_1_1assets_1_1asset__id_1a0a5d805817b813452131f038985f4edc"></a>

### `space`

```cpp
namespace_id atlas::assets::asset_id::space
```

[Source](https://github.com/ocarizr/atlas-ui/blob/6f501187ce6b1972547d828204dc906766353e04/libs/asset_catalog/include/atlas/assets/catalog.hpp#L27)

Owning project namespace.

<a name="structatlas_1_1assets_1_1asset__id_1a7d10d73db6efbfda56b19ed70296158a"></a>

### `local`

```cpp
std::uint64_t atlas::assets::asset_id::local {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/6f501187ce6b1972547d828204dc906766353e04/libs/asset_catalog/include/atlas/assets/catalog.hpp#L28)

Positive ordinal allocated within the namespace.

## Public Func

<a name="structatlas_1_1assets_1_1asset__id_1a4fcf878fdce0f6d6f48ba2300a2b80d2"></a>

### `operator<=>`

```cpp
auto atlas::assets::asset_id::operator<=>(const asset_id &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/6f501187ce6b1972547d828204dc906766353e04/libs/asset_catalog/include/atlas/assets/catalog.hpp#L29)

Namespace then ordinal.

