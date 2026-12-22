# atlas::streaming::memory_asset

[Library index](library-streaming)

[Source](https://github.com/ocarizr/atlas-ui/blob/fd31eca2f0b4cce4cbc9eb4d0567be06717c8cd3/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L33)

Pinned immutable backing bytes; external aliases must not mutate the same storage.

## Public Attrib

<a name="structatlas_1_1streaming_1_1memory__asset_1a0237af795c44631cc19df695b322bd61"></a>

### `bytes`

```cpp
std::shared_ptr<const asset_bytes> atlas::streaming::memory_asset::bytes
```

[Source](https://github.com/ocarizr/atlas-ui/blob/fd31eca2f0b4cce4cbc9eb4d0567be06717c8cd3/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L36)

Shared immutable source bytes; external aliases must not mutate them.

