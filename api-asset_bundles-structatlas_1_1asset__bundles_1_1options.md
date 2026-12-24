# atlas::asset_bundles::options

[Library index](library-asset_bundles)

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/asset_bundles/include/atlas/asset_bundles/writer.hpp#L53)

Physical placement limits including headers and padding.

## Public Attrib

<a name="structatlas_1_1asset__bundles_1_1options_1adb507cf8b24806484b9fd7069aeb0c27"></a>

### `chunk_bytes`

```cpp
std::uint64_t atlas::asset_bundles::options::chunk_bytes = 65536
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/asset_bundles/include/atlas/asset_bundles/writer.hpp#L55)

Logical bytes per full chunk.

<a name="structatlas_1_1asset__bundles_1_1options_1ab018b6e572bd6f366948b984eeb18fb6"></a>

### `member_bytes`

```cpp
std::uint64_t atlas::asset_bundles::options::member_bytes = 67108864
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/asset_bundles/include/atlas/asset_bundles/writer.hpp#L56)

Maximum encoded member length.

<a name="structatlas_1_1asset__bundles_1_1options_1afae6ae45aef015ba80295053dea332f6"></a>

### `codec`

```cpp
compression atlas::asset_bundles::options::codec = compression::none
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/asset_bundles/include/atlas/asset_bundles/writer.hpp#L57)

Optional compression before storage encoding.

<a name="structatlas_1_1asset__bundles_1_1options_1accdaae82451b1c9f54b20c2346a4efbe"></a>

### `protection`

```cpp
encryption atlas::asset_bundles::options::protection {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/asset_bundles/include/atlas/asset_bundles/writer.hpp#L58)

Optional authenticated encryption.

