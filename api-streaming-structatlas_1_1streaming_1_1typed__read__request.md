# atlas::streaming::typed_read_request

[Library index](library-streaming)

[Source](https://github.com/ocarizr/atlas-ui/blob/b00c40962e316e05a95eb31c4e7722f73e1edb50/libs/streaming/include/atlas/streaming/catalog_streamer.hpp#L59)

Exact range relative to a typed asset, independent of physical backing and offset.

## Public Attrib

<a name="structatlas_1_1streaming_1_1typed__read__request_1aea2a32942f847887a2e0573e85e6c63f"></a>

### `reference`

```cpp
assets::asset_ref atlas::streaming::typed_read_request::reference
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b00c40962e316e05a95eb31c4e7722f73e1edb50/libs/streaming/include/atlas/streaming/catalog_streamer.hpp#L61)

Identity and expected type.

<a name="structatlas_1_1streaming_1_1typed__read__request_1a2af9dfa1477bd768353b6a417f632502"></a>

### `offset`

```cpp
std::uint64_t atlas::streaming::typed_read_request::offset {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b00c40962e316e05a95eb31c4e7722f73e1edb50/libs/streaming/include/atlas/streaming/catalog_streamer.hpp#L62)

Asset-relative byte offset.

<a name="structatlas_1_1streaming_1_1typed__read__request_1a1a706fa57c2c8cd5140d36fc76173795"></a>

### `size`

```cpp
std::size_t atlas::streaming::typed_read_request::size {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b00c40962e316e05a95eb31c4e7722f73e1edb50/libs/streaming/include/atlas/streaming/catalog_streamer.hpp#L63)

Requested byte count.

<a name="structatlas_1_1streaming_1_1typed__read__request_1a32de10650b80d6c306d9b757d55299c9"></a>

### `expected_revision`

```cpp
std::uint64_t atlas::streaming::typed_read_request::expected_revision {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b00c40962e316e05a95eb31c4e7722f73e1edb50/libs/streaming/include/atlas/streaming/catalog_streamer.hpp#L64)

Zero accepts the mounted revision.

