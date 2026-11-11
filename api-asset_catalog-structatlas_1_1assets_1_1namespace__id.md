# atlas::assets::namespace_id

[Library index](library-asset_catalog)

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a6fad612004ba7d61c4d8ed71319990957bb25/libs/asset_catalog/include/atlas/assets/catalog.hpp#L18)

Nonzero project namespace provisioned once by the composition root.

## Public Attrib

<a name="structatlas_1_1assets_1_1namespace__id_1aad811883cc818980d26925decc92fc15"></a>

### `bytes`

```cpp
std::array<std::uint8_t, 16> atlas::assets::namespace_id::bytes {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a6fad612004ba7d61c4d8ed71319990957bb25/libs/asset_catalog/include/atlas/assets/catalog.hpp#L20)

Fixed-width persistent namespace value.

## Public Func

<a name="structatlas_1_1assets_1_1namespace__id_1a41ec137f6dcbd52fdeb48a88191d8d39"></a>

### `operator<=>`

```cpp
auto atlas::assets::namespace_id::operator<=>(const namespace_id &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a6fad612004ba7d61c4d8ed71319990957bb25/libs/asset_catalog/include/atlas/assets/catalog.hpp#L21)

Canonical byte ordering.

