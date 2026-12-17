# atlas::streaming::bundle_mount

[Library index](library-streaming)

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/streaming/include/atlas/streaming/catalog_streamer.hpp#L21)

Explicit runtime selection of a read-only bundle package.

## Public Attrib

<a name="structatlas_1_1streaming_1_1bundle__mount_1a8b7c675cc56886d0c49ee0f91b27ecd2"></a>

### `directory`

```cpp
std::filesystem::path atlas::streaming::bundle_mount::directory
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/streaming/include/atlas/streaming/catalog_streamer.hpp#L24)

Existing absolute package directory authorized by the host.

<a name="structatlas_1_1streaming_1_1bundle__mount_1ab21b48f14af382c92c249703b959272c"></a>

### `manifest`

```cpp
std::filesystem::path atlas::streaming::bundle_mount::manifest
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/streaming/include/atlas/streaming/catalog_streamer.hpp#L25)

Manifest path relative to the package directory.

<a name="structatlas_1_1streaming_1_1bundle__mount_1ade743067539c95d47e2346fe42eba991"></a>

### `max_manifest_bytes`

```cpp
std::size_t atlas::streaming::bundle_mount::max_manifest_bytes {std::size_t{8} * 1024 *
                                   1024}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/streaming/include/atlas/streaming/catalog_streamer.hpp#L26)

Maximum acquired manifest extent.

<a name="structatlas_1_1streaming_1_1bundle__mount_1aeee0c76b654428c13f38b1934d37a9c8"></a>

### `keys`

```cpp
asset_crypto::key_provider atlas::streaming::bundle_mount::keys {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/streaming/include/atlas/streaming/catalog_streamer.hpp#L28)

Explicit project-scoped credentials.

<a name="structatlas_1_1streaming_1_1bundle__mount_1a6ff11680696629d6cc2da74fb23588ea"></a>

### `require_encryption`

```cpp
bool atlas::streaming::bundle_mount::require_encryption {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/streaming/include/atlas/streaming/catalog_streamer.hpp#L29)

Reject replacement by a plain package.

<a name="structatlas_1_1streaming_1_1bundle__mount_1a8d8fb34655ec7fab6a32c7ee89fb48e9"></a>

### `expected_space`

```cpp
std::optional<assets::namespace_id> atlas::streaming::bundle_mount::expected_space {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/streaming/include/atlas/streaming/catalog_streamer.hpp#L30)

Trusted project identity, if pinned.

