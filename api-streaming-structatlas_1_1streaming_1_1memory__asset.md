# atlas::streaming::memory_asset

[Library index](library-streaming)

[Source](https://github.com/ocarizr/atlas-ui/blob/280fa9bb495dc9651f7b585c46d352ce3a9f592f/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L27)

Pinned immutable backing bytes; external aliases must not mutate the same storage.

## Public Attrib

<a name="structatlas_1_1streaming_1_1memory__asset_1a0237af795c44631cc19df695b322bd61"></a>

### `bytes`

```cpp
std::shared_ptr<const asset_bytes> atlas::streaming::memory_asset::bytes
```

[Source](https://github.com/ocarizr/atlas-ui/blob/280fa9bb495dc9651f7b585c46d352ce3a9f592f/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L30)

Shared immutable source bytes; external aliases must not mutate them.

