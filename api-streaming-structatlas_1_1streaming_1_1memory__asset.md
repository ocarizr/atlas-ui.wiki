# atlas::streaming::memory_asset

[Library index](library-streaming)

[Source](https://github.com/ocarizr/atlas-ui/blob/cc6be3677d19ca86814b05cf182e2fc0c32450f8/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L33)

Pinned immutable backing bytes; external aliases must not mutate the same storage.

## Public Attrib

<a name="structatlas_1_1streaming_1_1memory__asset_1a0237af795c44631cc19df695b322bd61"></a>

### `bytes`

```cpp
std::shared_ptr<const asset_bytes> atlas::streaming::memory_asset::bytes
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cc6be3677d19ca86814b05cf182e2fc0c32450f8/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L36)

Shared immutable source bytes; external aliases must not mutate them.

