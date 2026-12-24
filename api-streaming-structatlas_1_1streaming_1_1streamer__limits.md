# atlas::streaming::streamer_limits

[Library index](library-streaming)

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L108)

Per-read size and accepted-operation limits, including completion callbacks in flight.

## Public Attrib

<a name="structatlas_1_1streaming_1_1streamer__limits_1ac5383c73c0ddc6bfff7af25f2123096c"></a>

### `max_read_bytes`

```cpp
std::size_t atlas::streaming::streamer_limits::max_read_bytes {std::size_t{4} * 1024 * 1024}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L111)

Largest accepted exact read; larger assets must be requested in ranges.

<a name="structatlas_1_1streaming_1_1streamer__limits_1aed24dcdbff0fc599dc1fcdd75c36b89d"></a>

### `max_pending_requests`

```cpp
std::size_t atlas::streaming::streamer_limits::max_pending_requests {32}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L113)

Accepted read-operation limit including completion callbacks in flight.

<a name="structatlas_1_1streaming_1_1streamer__limits_1ac90c466f1c231136598419fd6335910c"></a>

### `max_resident_bytes`

```cpp
std::size_t atlas::streaming::streamer_limits::max_resident_bytes {std::size_t{64} * 1024 * 1024}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L116)

Maximum requested output bytes reserved or retained by consumers, excluding source data and metadata.

<a name="structatlas_1_1streaming_1_1streamer__limits_1a7d95a78de72d02d93c9bc6f97a6dcd5f"></a>

### `parallel_copy_threshold`

```cpp
std::size_t atlas::streaming::streamer_limits::parallel_copy_threshold {0}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L119)

Opt-in minimum copy size for disjoint children on an available pool; zero disables uncalibrated splitting.

<a name="structatlas_1_1streaming_1_1streamer__limits_1a545fa9f5f195b079c91a95eb631a5742"></a>

### `copy_grain_bytes`

```cpp
std::size_t atlas::streaming::streamer_limits::copy_grain_bytes {std::size_t{256} * 1024}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L122)

Positive cache-line-multiple target chunk size; runtime also caps chunk count by worker count.

<a name="structatlas_1_1streaming_1_1streamer__limits_1a8f3797edfbd0016dcc87aad3fd9b840a"></a>

### `max_io_requests`

```cpp
std::size_t atlas::streaming::streamer_limits::max_io_requests {4}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L124)

Maximum outstanding file operations and their per-request native handles.

<a name="structatlas_1_1streaming_1_1streamer__limits_1a09db29c0a6525a233c140dbbe4479458"></a>

### `max_bundle_temporary_bytes`

```cpp
std::size_t atlas::streaming::streamer_limits::max_bundle_temporary_bytes {std::size_t{8} * 1024 * 1024}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L126)

Shared bundle budget for transfers, decoded chunks and codec workspace.

