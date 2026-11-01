# atlas::streaming::asset_streamer

[Library index](library-streaming)

[Source](https://github.com/ocarizr/atlas-ui/blob/280fa9bb495dc9651f7b585c46d352ce3a9f592f/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L73)

Callbacks run on CPU jobs and must not block. Only the creating coordinator may call shutdown/destruct; keep the job_system alive until shutdown finishes. Stop external callers before destroying the streamer.

## Public Func

<a name="classatlas_1_1streaming_1_1asset__streamer_1a499e99d9cc7c6ae74f37f9371b24726d"></a>

### `asset_streamer`

```cpp
atlas::streaming::asset_streamer::asset_streamer(jobs::job_system &jobs, asset_catalog catalog, streamer_limits limits={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/280fa9bb495dc9651f7b585c46d352ce3a9f592f/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L82)

Own an immutable catalog and persistent I/O thread while borrowing a pool that must outlive draining.

- **jobs**: Application-owned pool that must outlive accepted streamer work and draining.

- **catalog**: Immutable logical source registrations; memory aliases must remain immutable.

- **limits**: Positive per-read and in-flight request budgets.

<a name="classatlas_1_1streaming_1_1asset__streamer_1a2db72aeec3c9b9309b4527b01907ebec"></a>

### `~asset_streamer`

```cpp
atlas::streaming::asset_streamer::~asset_streamer()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/280fa9bb495dc9651f7b585c46d352ce3a9f592f/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L85)

Drain accepted work and release persistent resources; callers must obey the enclosing coordinator/lifetime contract.

<a name="classatlas_1_1streaming_1_1asset__streamer_1a1e5d460843072b6e382bb6b805701356"></a>

### `asset_streamer`

```cpp
atlas::streaming::asset_streamer::asset_streamer(const asset_streamer &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/280fa9bb495dc9651f7b585c46d352ce3a9f592f/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L88)

Own an immutable catalog and persistent I/O thread while borrowing a pool that must outlive draining.

<a name="classatlas_1_1streaming_1_1asset__streamer_1ad5741e5e8113c323459a73b1bc95c64d"></a>

### `operator=`

```cpp
asset_streamer & atlas::streaming::asset_streamer::operator=(const asset_streamer &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/280fa9bb495dc9651f7b585c46d352ce3a9f592f/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L90)

Disable copy construction/assignment to preserve unique lifecycle ownership.

<a name="classatlas_1_1streaming_1_1asset__streamer_1a02bd9db3747bee3c851da13132289572"></a>

### `asset_streamer`

```cpp
atlas::streaming::asset_streamer::asset_streamer(asset_streamer &&)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/280fa9bb495dc9651f7b585c46d352ce3a9f592f/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L93)

Own an immutable catalog and persistent I/O thread while borrowing a pool that must outlive draining.

<a name="classatlas_1_1streaming_1_1asset__streamer_1a1fe715739e7e2253325d3ca7a1beb7bb"></a>

### `operator=`

```cpp
asset_streamer & atlas::streaming::asset_streamer::operator=(asset_streamer &&)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/280fa9bb495dc9651f7b585c46d352ce3a9f592f/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L95)

Disable move construction/assignment to preserve unique lifecycle ownership.

<a name="classatlas_1_1streaming_1_1asset__streamer_1a76a2f5e6d1d273aaa1bd6fbf83d56ecc"></a>

### `read`

```cpp
std::future< void > atlas::streaming::asset_streamer::read(read_request request, read_completion completion)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/280fa9bb495dc9651f7b585c46d352ce3a9f592f/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L99)

The future observes callback completion/errors; wait only on coordinators. Accepted source/read failures reach the callback as exception_ptr.

<a name="classatlas_1_1streaming_1_1asset__streamer_1a42d08b20262f0bf266b08c86fc06aa1f"></a>

### `shutdown`

```cpp
void atlas::streaming::asset_streamer::shutdown()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/280fa9bb495dc9651f7b585c46d352ce3a9f592f/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L102)

On the creating coordinator, reject new reads, drain accepted callbacks and join I/O before destroying storage.

