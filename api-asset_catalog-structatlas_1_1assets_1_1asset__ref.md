# atlas::assets::asset_ref

[Library index](library-asset_catalog)

[Source](https://github.com/ocarizr/atlas-ui/blob/eb23c1666fd2ae2f02531decda0bc421fd5c0d70/libs/asset_catalog/include/atlas/assets/catalog.hpp#L62)

Authoring reference contains the stable ID and expected type only.

## Public Attrib

<a name="structatlas_1_1assets_1_1asset__ref_1a20cd5cca346907e1ff7d1ab511845c41"></a>

### `id`

```cpp
asset_id atlas::assets::asset_ref::id
```

[Source](https://github.com/ocarizr/atlas-ui/blob/eb23c1666fd2ae2f02531decda0bc421fd5c0d70/libs/asset_catalog/include/atlas/assets/catalog.hpp#L64)

Stable persistent identity.

<a name="structatlas_1_1assets_1_1asset__ref_1aaca7c74ac47184bb336042cbe8e52e8b"></a>

### `type`

```cpp
asset_type atlas::assets::asset_ref::type {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/eb23c1666fd2ae2f02531decda0bc421fd5c0d70/libs/asset_catalog/include/atlas/assets/catalog.hpp#L65)

Expected kind checked when resolving.

## Public Func

<a name="structatlas_1_1assets_1_1asset__ref_1a53d2220febe7f9b1cecc9c2d8dd77b4e"></a>

### `operator<=>`

```cpp
auto atlas::assets::asset_ref::operator<=>(const asset_ref &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/eb23c1666fd2ae2f02531decda0bc421fd5c0d70/libs/asset_catalog/include/atlas/assets/catalog.hpp#L66)

Exact typed identity comparison.

