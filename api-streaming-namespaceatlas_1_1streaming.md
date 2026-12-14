# atlas::streaming

[Library index](library-streaming)

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L27)



- [atlas::streaming::asset_metadata](api-streaming-structatlas_1_1streaming_1_1asset__metadata)

- [atlas::streaming::asset_route](api-streaming-structatlas_1_1streaming_1_1asset__route)

- [atlas::streaming::asset_streamer](api-streaming-classatlas_1_1streaming_1_1asset__streamer)

- [atlas::streaming::bundle_mount](api-streaming-structatlas_1_1streaming_1_1bundle__mount)

- [atlas::streaming::catalog_streamer](api-streaming-classatlas_1_1streaming_1_1catalog__streamer)

- [atlas::streaming::file_snapshot](api-streaming-classatlas_1_1streaming_1_1file__snapshot)

- [atlas::streaming::full_read_request](api-streaming-structatlas_1_1streaming_1_1full__read__request)

- [atlas::streaming::loose_file_asset](api-streaming-structatlas_1_1streaming_1_1loose__file__asset)

- [atlas::streaming::memory_asset](api-streaming-structatlas_1_1streaming_1_1memory__asset)

- [atlas::streaming::read_options](api-streaming-structatlas_1_1streaming_1_1read__options)

- [atlas::streaming::read_request](api-streaming-structatlas_1_1streaming_1_1read__request)

- [atlas::streaming::read_stamp](api-streaming-structatlas_1_1streaming_1_1read__stamp)

- [atlas::streaming::source_changed](api-streaming-classatlas_1_1streaming_1_1source__changed)

- [atlas::streaming::source_root](api-streaming-structatlas_1_1streaming_1_1source__root)

- [atlas::streaming::storage_mount](api-streaming-structatlas_1_1streaming_1_1storage__mount)

- [atlas::streaming::streamer_limits](api-streaming-structatlas_1_1streaming_1_1streamer__limits)

- [atlas::streaming::streamer_statistics](api-streaming-structatlas_1_1streaming_1_1streamer__statistics)

- [atlas::streaming::typed_read_request](api-streaming-structatlas_1_1streaming_1_1typed__read__request)

## Typedef

<a name="asset__streamer_8hpp_1a7a57f2c74e45f693dfe567e35aef9581"></a>

### `asset_bytes`

```cpp
using atlas::streaming::asset_bytes = std::pmr::vector<std::uint8_t>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L30)

Owned contiguous bytes delivered immutably by the streamer.

<a name="asset__streamer_8hpp_1ab6600bd19d487f7951171ac0c1c1d511"></a>

### `asset_source`

```cpp
using atlas::streaming::asset_source = std::variant<memory_asset, loose_file_asset, file_snapshot>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L90)

Registered memory, live path or captured file generation.

<a name="asset__streamer_8hpp_1a05fbc979db7154e714c2aea48c37dc5c"></a>

### `asset_catalog`

```cpp
using atlas::streaming::asset_catalog = std::unordered_map<std::string, asset_source>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L92)

Immutable logical asset-ID to registered source mapping.

<a name="asset__streamer_8hpp_1aa8b4058c1902ab04aa460eff467a8190"></a>

### `read_result`

```cpp
using atlas::streaming::read_result = std::variant<std::shared_ptr<const asset_bytes>, std::exception_ptr>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L169)

Owned immutable exact bytes or the original acquisition failure.

<a name="asset__streamer_8hpp_1aa4a075d2d1a9fb54c853ab20a9c643ab"></a>

### `read_completion`

```cpp
using atlas::streaming::read_completion = std::function<void(read_result)>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L171)

Ready-result callback executed as CPU work; it must not block on another read.

<a name="catalog__streamer_8hpp_1a9a9ed0f9fc251836d31454582e0193ce"></a>

### `typed_read_completion`

```cpp
using atlas::streaming::typed_read_completion = std::function<void(read_stamp, read_result)>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/streaming/include/atlas/streaming/catalog_streamer.hpp#L91)

Ready callback owns its result and carries the generation to the publication owner.

## Func

<a name="catalog__streamer_8hpp_1ada52333d7683967ebb003dfc04cb3b0e"></a>

### `prepare_loose_mount`

```cpp
storage_mount atlas::streaming::prepare_loose_mount(const assets::catalog &catalog, std::span< const source_root > roots, const diagnostics::services &sinks={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/streaming/include/atlas/streaming/catalog_streamer.hpp#L54)

Validate canonical containment and logical lengths before registering loose files.

