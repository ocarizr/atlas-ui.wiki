# atlas::streaming::read_stamp

[Library index](library-streaming)

[Source](https://github.com/ocarizr/atlas-ui/blob/78f376db5e30eb15215b9666e39a8d1cb600a8a7/libs/streaming/include/atlas/streaming/catalog_streamer.hpp#L68)

Process-local publication token; never serialize it into authoring data.

## Public Attrib

<a name="structatlas_1_1streaming_1_1read__stamp_1ac6d2453480751f3b0c95eb51e1d11169"></a>

### `reference`

```cpp
assets::asset_ref atlas::streaming::read_stamp::reference
```

[Source](https://github.com/ocarizr/atlas-ui/blob/78f376db5e30eb15215b9666e39a8d1cb600a8a7/libs/streaming/include/atlas/streaming/catalog_streamer.hpp#L70)

Exact mounted asset.

<a name="structatlas_1_1streaming_1_1read__stamp_1ae9400ffc952514cabedbafa775097812"></a>

### `revision`

```cpp
std::uint64_t atlas::streaming::read_stamp::revision {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/78f376db5e30eb15215b9666e39a8d1cb600a8a7/libs/streaming/include/atlas/streaming/catalog_streamer.hpp#L71)

Mounted authored content revision.

<a name="structatlas_1_1streaming_1_1read__stamp_1a9680475ce54ec585492dcd7acd22d8ea"></a>

### `mount_generation`

```cpp
std::uint64_t atlas::streaming::read_stamp::mount_generation {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/78f376db5e30eb15215b9666e39a8d1cb600a8a7/libs/streaming/include/atlas/streaming/catalog_streamer.hpp#L72)

Distinguishes replacement mounts even at equal revision.

