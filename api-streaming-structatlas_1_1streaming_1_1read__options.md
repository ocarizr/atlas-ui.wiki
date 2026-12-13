# atlas::streaming::read_options

[Library index](library-streaming)

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L124)

CPU priority and cancellation; native pending transfers receive best-effort OS cancellation.

## Public Attrib

<a name="structatlas_1_1streaming_1_1read__options_1a471790c6d791f458b63ac19f62d00f08"></a>

### `priority`

```cpp
jobs::job_priority atlas::streaming::read_options::priority {jobs::job_priority::background}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L127)

Weighted scheduler class used by ready acquisition/delivery work.

<a name="structatlas_1_1streaming_1_1read__options_1a6a018740643098e6fbf424b069c90fb0"></a>

### `cancellation`

```cpp
std::stop_token atlas::streaming::read_options::cancellation {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L130)

Caller-owned cancellation signal checked before acquisition, between chunks and before delivery.

