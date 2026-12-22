# atlas::asset_bundles

[Library index](library-asset_bundles)

[Source](https://github.com/ocarizr/atlas-ui/blob/fd31eca2f0b4cce4cbc9eb4d0567be06717c8cd3/libs/asset_bundles/include/atlas/asset_bundles/writer.hpp#L12)



- [atlas::asset_bundles::payload](api-asset_bundles-structatlas_1_1asset__bundles_1_1payload)

- [atlas::asset_bundles::encryption](api-asset_bundles-structatlas_1_1asset__bundles_1_1encryption)

- [atlas::asset_bundles::options](api-asset_bundles-structatlas_1_1asset__bundles_1_1options)

- [atlas::asset_bundles::member](api-asset_bundles-structatlas_1_1asset__bundles_1_1member)

- [atlas::asset_bundles::package](api-asset_bundles-structatlas_1_1asset__bundles_1_1package)

## Enum

<a name="writer_8hpp_1a263ca47c3ca79a1ea0327d9b25f3328a"></a>

### `representation`

```cpp
representation
```

[Source](https://github.com/ocarizr/atlas-ui/blob/fd31eca2f0b4cce4cbc9eb4d0567be06717c8cd3/libs/asset_bundles/include/atlas/asset_bundles/writer.hpp#L16)

Select original bytes or the type's validated prepared envelope.

<a name="writer_8hpp_1a263ca47c3ca79a1ea0327d9b25f3328aa919c8b643b7133116b02fc0d9bb7df3f"></a>

#### `original`

Unmodified logical source.

<a name="writer_8hpp_1a263ca47c3ca79a1ea0327d9b25f3328aa91a51175128716cb88eb83b38017c377"></a>

#### `prepared`

Validated typed binary envelope.

<a name="writer_8hpp_1af241948545a468770167cf9ddf3a7b4e"></a>

### `compression`

```cpp
compression
```

[Source](https://github.com/ocarizr/atlas-ui/blob/fd31eca2f0b4cce4cbc9eb4d0567be06717c8cd3/libs/asset_bundles/include/atlas/asset_bundles/writer.hpp#L33)

Optional lossless storage profiles.

<a name="writer_8hpp_1af241948545a468770167cf9ddf3a7b4ea334c4a4c42fdb79d7ebc3e73b517e6f8"></a>

#### `none`

Plain Base64 chunks.

<a name="writer_8hpp_1af241948545a468770167cf9ddf3a7b4ea169b7910dcca3731773e130b0ce1ab5b"></a>

#### `zstd`

Store beneficial Zstandard frames before Base64 encoding.

## Typedef

<a name="writer_8hpp_1a06193daefbc6c0409e2036ff55dba5cb"></a>

### `buffer`

```cpp
using atlas::asset_bundles::buffer = std::vector<std::byte>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/fd31eca2f0b4cce4cbc9eb4d0567be06717c8cd3/libs/asset_bundles/include/atlas/asset_bundles/writer.hpp#L14)

Owned binary output.

## Func

<a name="writer_8hpp_1aa19888abfd7e05023678440cdf764b72"></a>

### `validate_inputs`

```cpp
void atlas::asset_bundles::validate_inputs(const assets::catalog &snapshot, std::span< const assets::asset_ref > roots, std::span< const payload > inputs, const options &profile={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/fd31eca2f0b4cce4cbc9eb4d0567be06717c8cd3/libs/asset_bundles/include/atlas/asset_bundles/writer.hpp#L78)

Validate the selected payloads and placement without allocating bundle members.

<a name="writer_8hpp_1a8b4901dcc03ff93d712080ae05262abd"></a>

### `write`

```cpp
package atlas::asset_bundles::write(const assets::catalog &snapshot, std::span< const assets::asset_ref > roots, std::span< const payload > inputs, const options &profile={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/fd31eca2f0b4cce4cbc9eb4d0567be06717c8cd3/libs/asset_bundles/include/atlas/asset_bundles/writer.hpp#L83)

Construct privately and validate before returning. Reject invalid inputs with invalid_argument.

<a name="writer_8hpp_1aad280937bb08ceab66e13c6c7e96c7e2"></a>

### `validate`

```cpp
void atlas::asset_bundles::validate(const package &candidate, const assets::catalog &snapshot, std::span< const assets::asset_ref > roots, std::span< const payload > inputs, const options &profile={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/fd31eca2f0b4cce4cbc9eb4d0567be06717c8cd3/libs/asset_bundles/include/atlas/asset_bundles/writer.hpp#L87)

Verify exact canonical output against trusted build inputs without trusting file fields.

