# atlas::asset_bundles

[Library index](library-asset_bundles)

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/asset_bundles/include/atlas/asset_bundles/writer.hpp#L10)



- [atlas::asset_bundles::payload](api-asset_bundles-structatlas_1_1asset__bundles_1_1payload)

- [atlas::asset_bundles::options](api-asset_bundles-structatlas_1_1asset__bundles_1_1options)

- [atlas::asset_bundles::member](api-asset_bundles-structatlas_1_1asset__bundles_1_1member)

- [atlas::asset_bundles::package](api-asset_bundles-structatlas_1_1asset__bundles_1_1package)

## Enum

<a name="writer_8hpp_1a263ca47c3ca79a1ea0327d9b25f3328a"></a>

### `representation`

```cpp
representation
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/asset_bundles/include/atlas/asset_bundles/writer.hpp#L14)

Select original bytes or the type's validated prepared envelope.

<a name="writer_8hpp_1a263ca47c3ca79a1ea0327d9b25f3328aa919c8b643b7133116b02fc0d9bb7df3f"></a>

#### `original`

Unmodified logical source.

<a name="writer_8hpp_1a263ca47c3ca79a1ea0327d9b25f3328aa91a51175128716cb88eb83b38017c377"></a>

#### `prepared`

Validated typed binary envelope.

## Typedef

<a name="writer_8hpp_1a06193daefbc6c0409e2036ff55dba5cb"></a>

### `buffer`

```cpp
using atlas::asset_bundles::buffer = std::vector<std::byte>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/asset_bundles/include/atlas/asset_bundles/writer.hpp#L12)

Owned binary output.

## Func

<a name="writer_8hpp_1acb3c6cacc12924c6239cf1e3b4603a5e"></a>

### `validate_inputs`

```cpp
void atlas::asset_bundles::validate_inputs(const assets::catalog &snapshot, std::span< const assets::asset_ref > roots, std::span< const payload > inputs, options profile={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/asset_bundles/include/atlas/asset_bundles/writer.hpp#L54)

Validate the selected payloads and placement without allocating bundle members.

<a name="writer_8hpp_1ada3e707dedc6d69222fee8d2a9cf2881"></a>

### `write`

```cpp
package atlas::asset_bundles::write(const assets::catalog &snapshot, std::span< const assets::asset_ref > roots, std::span< const payload > inputs, options profile={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/asset_bundles/include/atlas/asset_bundles/writer.hpp#L59)

Construct privately and validate before returning. Reject invalid inputs with invalid_argument.

<a name="writer_8hpp_1a5be965e2c16b089a88f8290b3a7db4a8"></a>

### `validate`

```cpp
void atlas::asset_bundles::validate(const package &candidate, const assets::catalog &snapshot, std::span< const assets::asset_ref > roots, std::span< const payload > inputs, options profile={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/asset_bundles/include/atlas/asset_bundles/writer.hpp#L63)

Verify exact canonical output against trusted build inputs without trusting file fields.

