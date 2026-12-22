# atlas::streaming::asset_metadata

[Library index](library-streaming)

[Source](https://github.com/ocarizr/atlas-ui/blob/e645b366565e5da2d874fe644269752527de69f0/libs/streaming/include/atlas/streaming/catalog_streamer.hpp#L80)

Logical metadata for one immutable mount, independent of its backing storage.

## Public Attrib

<a name="structatlas_1_1streaming_1_1asset__metadata_1ab2a95bcf3a40b73667bb24a758f8db36"></a>

### `stamp`

```cpp
read_stamp atlas::streaming::asset_metadata::stamp
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e645b366565e5da2d874fe644269752527de69f0/libs/streaming/include/atlas/streaming/catalog_streamer.hpp#L82)

Typed persistent identity, revision and mount generation.

<a name="structatlas_1_1streaming_1_1asset__metadata_1aec2d3f9718457200bf425956149e25bf"></a>

### `byte_size`

```cpp
std::uint64_t atlas::streaming::asset_metadata::byte_size {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e645b366565e5da2d874fe644269752527de69f0/libs/streaming/include/atlas/streaming/catalog_streamer.hpp#L83)

Logical payload length in bytes.

