# atlas::streaming::streamer_limits

[Library index](library-streaming)

[Source](https://github.com/ocarizr/atlas-ui/blob/51002a056fc9b033f74846f2ef6fd1f8a37b5caf/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L57)

Per-read size and accepted-operation limits, including completion callbacks in flight.

## Public Attrib

<a name="structatlas_1_1streaming_1_1streamer__limits_1ac5383c73c0ddc6bfff7af25f2123096c"></a>

### `max_read_bytes`

```cpp
std::size_t atlas::streaming::streamer_limits::max_read_bytes {std::size_t{4} * 1024 * 1024}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/51002a056fc9b033f74846f2ef6fd1f8a37b5caf/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L60)

Largest accepted exact read; larger assets must be requested in ranges.

<a name="structatlas_1_1streaming_1_1streamer__limits_1aed24dcdbff0fc599dc1fcdd75c36b89d"></a>

### `max_pending_requests`

```cpp
std::size_t atlas::streaming::streamer_limits::max_pending_requests {32}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/51002a056fc9b033f74846f2ef6fd1f8a37b5caf/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L62)

Accepted read-operation limit including completion callbacks in flight.

