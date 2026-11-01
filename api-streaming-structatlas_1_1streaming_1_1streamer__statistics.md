# atlas::streaming::streamer_statistics

[Library index](library-streaming)

[Source](https://github.com/ocarizr/atlas-ui/blob/5b01fbde1ce6b13c09d945067f71d7c548aa68f5/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L87)

Observational counters; byte reservations include outputs retained after delivery.

## Public Attrib

<a name="structatlas_1_1streaming_1_1streamer__statistics_1ab826478e7bc2bb4f42c89d27f56c7057"></a>

### `pending`

```cpp
std::size_t atlas::streaming::streamer_statistics::pending
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5b01fbde1ce6b13c09d945067f71d7c548aa68f5/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L90)

Accepted operations whose completion delivery has not retired.

<a name="structatlas_1_1streaming_1_1streamer__statistics_1abf0f87f181a41368eab2ce65300a29b9"></a>

### `resident_bytes`

```cpp
std::size_t atlas::streaming::streamer_statistics::resident_bytes
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5b01fbde1ce6b13c09d945067f71d7c548aa68f5/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L92)

Bytes reserved for reads or held by live output buffers.

<a name="structatlas_1_1streaming_1_1streamer__statistics_1ace5895ab4559a4390d61916682e82f87"></a>

### `peak_resident_bytes`

```cpp
std::size_t atlas::streaming::streamer_statistics::peak_resident_bytes
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5b01fbde1ce6b13c09d945067f71d7c548aa68f5/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L94)

Highest observed simultaneously reserved output byte count.

<a name="structatlas_1_1streaming_1_1streamer__statistics_1a43db8e9bbf1e6b2466e55e9dfe69c997"></a>

### `serial_copies`

```cpp
std::size_t atlas::streaming::streamer_statistics::serial_copies
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5b01fbde1ce6b13c09d945067f71d7c548aa68f5/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L96)

Reads that used one CPU copy without child dispatch.

<a name="structatlas_1_1streaming_1_1streamer__statistics_1afb4cf9bf95d53731d7d6044acb74253c"></a>

### `parallel_copies`

```cpp
std::size_t atlas::streaming::streamer_statistics::parallel_copies
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5b01fbde1ce6b13c09d945067f71d7c548aa68f5/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L98)

Reads partitioned into disjoint attached copy jobs.

<a name="structatlas_1_1streaming_1_1streamer__statistics_1a48fc79bdc80ca6dcb2fad4717d4b03c8"></a>

### `completed`

```cpp
std::size_t atlas::streaming::streamer_statistics::completed
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5b01fbde1ce6b13c09d945067f71d7c548aa68f5/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L100)

Retired completion deliveries, including errors and cancellation.

<a name="structatlas_1_1streaming_1_1streamer__statistics_1a1a43f6fd54960dfaa87a78ad921134a7"></a>

### `failed`

```cpp
std::size_t atlas::streaming::streamer_statistics::failed
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5b01fbde1ce6b13c09d945067f71d7c548aa68f5/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L102)

Retired acquisition/cancellation or callback failures.

