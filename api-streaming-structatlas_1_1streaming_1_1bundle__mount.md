# atlas::streaming::bundle_mount

[Library index](library-streaming)

[Source](https://github.com/ocarizr/atlas-ui/blob/b00c40962e316e05a95eb31c4e7722f73e1edb50/libs/streaming/include/atlas/streaming/catalog_streamer.hpp#L20)

Explicit runtime selection of a read-only bundle package.

## Public Attrib

<a name="structatlas_1_1streaming_1_1bundle__mount_1a8b7c675cc56886d0c49ee0f91b27ecd2"></a>

### `directory`

```cpp
std::filesystem::path atlas::streaming::bundle_mount::directory
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b00c40962e316e05a95eb31c4e7722f73e1edb50/libs/streaming/include/atlas/streaming/catalog_streamer.hpp#L23)

Existing absolute package directory authorized by the host.

<a name="structatlas_1_1streaming_1_1bundle__mount_1ab21b48f14af382c92c249703b959272c"></a>

### `manifest`

```cpp
std::filesystem::path atlas::streaming::bundle_mount::manifest
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b00c40962e316e05a95eb31c4e7722f73e1edb50/libs/streaming/include/atlas/streaming/catalog_streamer.hpp#L24)

Manifest path relative to the package directory.

<a name="structatlas_1_1streaming_1_1bundle__mount_1ade743067539c95d47e2346fe42eba991"></a>

### `max_manifest_bytes`

```cpp
std::size_t atlas::streaming::bundle_mount::max_manifest_bytes {std::size_t{8} * 1024 *
                                   1024}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b00c40962e316e05a95eb31c4e7722f73e1edb50/libs/streaming/include/atlas/streaming/catalog_streamer.hpp#L25)

Maximum acquired manifest extent.

