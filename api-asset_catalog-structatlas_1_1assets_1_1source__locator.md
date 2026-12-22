# atlas::assets::source_locator

[Library index](library-asset_catalog)

[Source](https://github.com/ocarizr/atlas-ui/blob/fd31eca2f0b4cce4cbc9eb4d0567be06717c8cd3/libs/asset_catalog/include/atlas/assets/catalog.hpp#L78)

Portable source location interpreted only by mounting infrastructure.

## Public Attrib

<a name="structatlas_1_1assets_1_1source__locator_1a5ed9428b39666b6c669c11301ec65777"></a>

### `root`

```cpp
std::string atlas::assets::source_locator::root
```

[Source](https://github.com/ocarizr/atlas-ui/blob/fd31eca2f0b4cce4cbc9eb4d0567be06717c8cd3/libs/asset_catalog/include/atlas/assets/catalog.hpp#L80)

Logical key from the project's authorized root configuration.

<a name="structatlas_1_1assets_1_1source__locator_1a31c1dc2b962bb8f033027d596127c602"></a>

### `path`

```cpp
std::string atlas::assets::source_locator::path
```

[Source](https://github.com/ocarizr/atlas-ui/blob/fd31eca2f0b4cce4cbc9eb4d0567be06717c8cd3/libs/asset_catalog/include/atlas/assets/catalog.hpp#L81)

Normalized relative path using forward slashes.

## Public Func

<a name="structatlas_1_1assets_1_1source__locator_1adc88dc9e0a05b8e0ecb3af575093de5a"></a>

### `operator==`

```cpp
bool atlas::assets::source_locator::operator==(const source_locator &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/fd31eca2f0b4cce4cbc9eb4d0567be06717c8cd3/libs/asset_catalog/include/atlas/assets/catalog.hpp#L82)

Exact authored spelling.

