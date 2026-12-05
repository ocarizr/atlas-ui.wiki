# atlas::streaming::asset_route

[Library index](library-streaming)

[Source](https://github.com/ocarizr/atlas-ui/blob/5088eba6ce7e46bc182766ef033cd6c0fc92f5d7/libs/streaming/include/atlas/streaming/catalog_streamer.hpp#L20)

Route a logical asset revision to a raw extent of a registered backing source.

## Public Attrib

<a name="structatlas_1_1streaming_1_1asset__route_1a26d1e3d4b57609367287b669aa88b482"></a>

### `reference`

```cpp
assets::asset_ref atlas::streaming::asset_route::reference
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5088eba6ce7e46bc182766ef033cd6c0fc92f5d7/libs/streaming/include/atlas/streaming/catalog_streamer.hpp#L22)

Exact typed asset reference.

<a name="structatlas_1_1streaming_1_1asset__route_1ab4665d8e1e6f097783816d6883ff2347"></a>

### `revision`

```cpp
std::uint64_t atlas::streaming::asset_route::revision {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5088eba6ce7e46bc182766ef033cd6c0fc92f5d7/libs/streaming/include/atlas/streaming/catalog_streamer.hpp#L23)

Must match the immutable catalog record.

<a name="structatlas_1_1streaming_1_1asset__route_1afb10aff33854d6e74d59724023acfc12"></a>

### `backing`

```cpp
std::string atlas::streaming::asset_route::backing
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5088eba6ce7e46bc182766ef033cd6c0fc92f5d7/libs/streaming/include/atlas/streaming/catalog_streamer.hpp#L24)

Logical key in this mount's low-level streamer registrations.

<a name="structatlas_1_1streaming_1_1asset__route_1ae43ce0d9ed80a8cd8a18516915fd15a0"></a>

### `offset`

```cpp
std::uint64_t atlas::streaming::asset_route::offset {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5088eba6ce7e46bc182766ef033cd6c0fc92f5d7/libs/streaming/include/atlas/streaming/catalog_streamer.hpp#L25)

Backing-relative start of the catalog's logical extent.

