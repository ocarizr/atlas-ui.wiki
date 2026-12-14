# atlas::asset_bundles::options

[Library index](library-asset_bundles)

[Source](https://github.com/ocarizr/atlas-ui/blob/b00c40962e316e05a95eb31c4e7722f73e1edb50/libs/asset_bundles/include/atlas/asset_bundles/writer.hpp#L38)

Physical placement limits including headers and padding.

## Public Attrib

<a name="structatlas_1_1asset__bundles_1_1options_1adb507cf8b24806484b9fd7069aeb0c27"></a>

### `chunk_bytes`

```cpp
std::uint64_t atlas::asset_bundles::options::chunk_bytes = 65536
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b00c40962e316e05a95eb31c4e7722f73e1edb50/libs/asset_bundles/include/atlas/asset_bundles/writer.hpp#L40)

Logical bytes per full chunk.

<a name="structatlas_1_1asset__bundles_1_1options_1ab018b6e572bd6f366948b984eeb18fb6"></a>

### `member_bytes`

```cpp
std::uint64_t atlas::asset_bundles::options::member_bytes = 67108864
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b00c40962e316e05a95eb31c4e7722f73e1edb50/libs/asset_bundles/include/atlas/asset_bundles/writer.hpp#L41)

Maximum encoded member length.

<a name="structatlas_1_1asset__bundles_1_1options_1afae6ae45aef015ba80295053dea332f6"></a>

### `codec`

```cpp
compression atlas::asset_bundles::options::codec = compression::none
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b00c40962e316e05a95eb31c4e7722f73e1edb50/libs/asset_bundles/include/atlas/asset_bundles/writer.hpp#L42)

Optional compression before storage encoding.

