# atlas::assets::namespace_id

[Library index](library-asset_catalog)

[Source](https://github.com/ocarizr/atlas-ui/blob/450d6106a2294cef741ac75336838cf15ebc423e/libs/asset_catalog/include/atlas/assets/catalog.hpp#L18)

Nonzero project namespace provisioned once by the composition root.

## Public Attrib

<a name="structatlas_1_1assets_1_1namespace__id_1aad811883cc818980d26925decc92fc15"></a>

### `bytes`

```cpp
std::array<std::uint8_t, 16> atlas::assets::namespace_id::bytes {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/450d6106a2294cef741ac75336838cf15ebc423e/libs/asset_catalog/include/atlas/assets/catalog.hpp#L20)

Fixed-width persistent namespace value.

## Public Func

<a name="structatlas_1_1assets_1_1namespace__id_1a41ec137f6dcbd52fdeb48a88191d8d39"></a>

### `operator<=>`

```cpp
auto atlas::assets::namespace_id::operator<=>(const namespace_id &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/450d6106a2294cef741ac75336838cf15ebc423e/libs/asset_catalog/include/atlas/assets/catalog.hpp#L21)

Canonical byte ordering.

