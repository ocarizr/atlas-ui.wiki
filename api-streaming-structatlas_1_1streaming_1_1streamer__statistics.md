# atlas::streaming::streamer_statistics

[Library index](library-streaming)

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L139)

Observational counters; byte reservations include outputs retained after delivery.

## Public Attrib

<a name="structatlas_1_1streaming_1_1streamer__statistics_1ab826478e7bc2bb4f42c89d27f56c7057"></a>

### `pending`

```cpp
std::size_t atlas::streaming::streamer_statistics::pending
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L142)

Accepted operations whose completion delivery has not retired.

<a name="structatlas_1_1streaming_1_1streamer__statistics_1abf0f87f181a41368eab2ce65300a29b9"></a>

### `resident_bytes`

```cpp
std::size_t atlas::streaming::streamer_statistics::resident_bytes
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L144)

Bytes reserved for reads or held by live output buffers.

<a name="structatlas_1_1streaming_1_1streamer__statistics_1ace5895ab4559a4390d61916682e82f87"></a>

### `peak_resident_bytes`

```cpp
std::size_t atlas::streaming::streamer_statistics::peak_resident_bytes
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L146)

Highest observed simultaneously reserved output byte count.

<a name="structatlas_1_1streaming_1_1streamer__statistics_1a43db8e9bbf1e6b2466e55e9dfe69c997"></a>

### `serial_copies`

```cpp
std::size_t atlas::streaming::streamer_statistics::serial_copies
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L148)

Reads that used one CPU copy without child dispatch.

<a name="structatlas_1_1streaming_1_1streamer__statistics_1afb4cf9bf95d53731d7d6044acb74253c"></a>

### `parallel_copies`

```cpp
std::size_t atlas::streaming::streamer_statistics::parallel_copies
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L150)

Reads partitioned into disjoint attached copy jobs.

<a name="structatlas_1_1streaming_1_1streamer__statistics_1a48fc79bdc80ca6dcb2fad4717d4b03c8"></a>

### `completed`

```cpp
std::size_t atlas::streaming::streamer_statistics::completed
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L152)

Retired completion deliveries, including errors and cancellation.

<a name="structatlas_1_1streaming_1_1streamer__statistics_1a1a43f6fd54960dfaa87a78ad921134a7"></a>

### `failed`

```cpp
std::size_t atlas::streaming::streamer_statistics::failed
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L154)

Retired acquisition/cancellation or callback failures.

<a name="structatlas_1_1streaming_1_1streamer__statistics_1ae1fff129b4444ba75f1a0af09f474936"></a>

### `io_in_flight`

```cpp
std::size_t atlas::streaming::streamer_statistics::io_in_flight
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L157)

Current admitted storage operations, including metadata/submission and pending transfers.

<a name="structatlas_1_1streaming_1_1streamer__statistics_1a88b774170943d0ba06d066c8e2bce727"></a>

### `peak_io_in_flight`

```cpp
std::size_t atlas::streaming::streamer_statistics::peak_io_in_flight
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L159)

Highest observed simultaneous storage-operation count.

<a name="structatlas_1_1streaming_1_1streamer__statistics_1a8ebc97dbc4ab16ae6c3a9b9f62d93808"></a>

### `io_cancellation_requests`

```cpp
std::size_t atlas::streaming::streamer_statistics::io_cancellation_requests
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L161)

Native cancellation API calls; requests do not imply confirmed aborted transfers.

<a name="structatlas_1_1streaming_1_1streamer__statistics_1ae2ca37dfb81260c45bcf30f4a8027e90"></a>

### `io_cancellation_races`

```cpp
std::size_t atlas::streaming::streamer_statistics::io_cancellation_races
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L163)

Native cancellation calls racing with already-completed operations.

<a name="structatlas_1_1streaming_1_1streamer__statistics_1aacfb050e4559e8949f4e46b1338ab648"></a>

### `io_cancellation_errors`

```cpp
std::size_t atlas::streaming::streamer_statistics::io_cancellation_errors
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L165)

Other native cancellation-call failures, still followed by completion draining.

<a name="structatlas_1_1streaming_1_1streamer__statistics_1a00673cb4827b24a5668f0b550762ab53"></a>

### `bundle_temporary_bytes`

```cpp
std::size_t atlas::streaming::streamer_statistics::bundle_temporary_bytes {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L167)

Temporary bytes reserved by accepted bundle reads.

<a name="structatlas_1_1streaming_1_1streamer__statistics_1a001e985b7b5317f8efc7e5ce6ef19888"></a>

### `peak_bundle_temporary_bytes`

```cpp
std::size_t atlas::streaming::streamer_statistics::peak_bundle_temporary_bytes {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L169)

Highest simultaneous temporary byte reservation.

