# atlas::assets::source_locator

[Library index](library-asset_catalog)

[Source](https://github.com/ocarizr/atlas-ui/blob/1b7011df0ad2ff137ef1b194b4108bcd2998ec91/libs/asset_catalog/include/atlas/assets/catalog.hpp#L70)

Portable source location interpreted only by mounting infrastructure.

## Public Attrib

<a name="structatlas_1_1assets_1_1source__locator_1a5ed9428b39666b6c669c11301ec65777"></a>

### `root`

```cpp
std::string atlas::assets::source_locator::root
```

[Source](https://github.com/ocarizr/atlas-ui/blob/1b7011df0ad2ff137ef1b194b4108bcd2998ec91/libs/asset_catalog/include/atlas/assets/catalog.hpp#L72)

Logical key from the project's authorized root configuration.

<a name="structatlas_1_1assets_1_1source__locator_1a31c1dc2b962bb8f033027d596127c602"></a>

### `path`

```cpp
std::string atlas::assets::source_locator::path
```

[Source](https://github.com/ocarizr/atlas-ui/blob/1b7011df0ad2ff137ef1b194b4108bcd2998ec91/libs/asset_catalog/include/atlas/assets/catalog.hpp#L73)

Normalized relative path using forward slashes.

## Public Func

<a name="structatlas_1_1assets_1_1source__locator_1adc88dc9e0a05b8e0ecb3af575093de5a"></a>

### `operator==`

```cpp
bool atlas::assets::source_locator::operator==(const source_locator &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/1b7011df0ad2ff137ef1b194b4108bcd2998ec91/libs/asset_catalog/include/atlas/assets/catalog.hpp#L74)

Exact authored spelling.

