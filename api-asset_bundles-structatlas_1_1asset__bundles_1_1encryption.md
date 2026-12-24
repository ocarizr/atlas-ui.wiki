# atlas::asset_bundles::encryption

[Library index](library-asset_bundles)

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/asset_bundles/include/atlas/asset_bundles/writer.hpp#L40)

Project policy. Key bytes are provided separately for each immutable credential ID.

## Public Attrib

<a name="structatlas_1_1asset__bundles_1_1encryption_1aab2a171966a4b9e0c191ac0385a36f33"></a>

### `algorithm`

```cpp
asset_crypto::suite atlas::asset_bundles::encryption::algorithm = asset_crypto::suite::none
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/asset_bundles/include/atlas/asset_bundles/writer.hpp#L43)

Suite shared by this package's index and payloads.

<a name="structatlas_1_1asset__bundles_1_1encryption_1ab036c02dcb43ef02180abbdc46db622e"></a>

### `default_key`

```cpp
asset_crypto::key_id atlas::asset_bundles::encryption::default_key {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/asset_bundles/include/atlas/asset_bundles/writer.hpp#L45)

Credential version used for the manifest and unmatched assets.

<a name="structatlas_1_1asset__bundles_1_1encryption_1ac5cf38b9a24a22955574daa2898e0258"></a>

### `type_keys`

```cpp
std::map<assets::asset_type, asset_crypto::key_id> atlas::asset_bundles::encryption::type_keys {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/asset_bundles/include/atlas/asset_bundles/writer.hpp#L47)

Credential overrides keyed by authored asset type.

<a name="structatlas_1_1asset__bundles_1_1encryption_1a9744b6e9d42cc125072460b0b03710b9"></a>

### `keys`

```cpp
asset_crypto::key_provider atlas::asset_bundles::encryption::keys {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/asset_bundles/include/atlas/asset_bundles/writer.hpp#L49)

External lookup owned by the host.

