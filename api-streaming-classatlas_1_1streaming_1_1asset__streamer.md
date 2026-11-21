# atlas::streaming::asset_streamer

[Library index](library-streaming)

[Source](https://github.com/ocarizr/atlas-ui/blob/b661158bfe7bf61b47b2c0bb216a7e8f5484227f/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L128)

Callbacks run on CPU jobs and must not block. Only the creating coordinator may call shutdown/destruct; keep the job_system alive until shutdown finishes. Stop external callers before destroying the streamer.

## Public Func

<a name="classatlas_1_1streaming_1_1asset__streamer_1a5a41da6e4de73fd6b6132fb23299aa03"></a>

### `asset_streamer`

```cpp
atlas::streaming::asset_streamer::asset_streamer(jobs::job_system &jobs, asset_catalog catalog, streamer_limits limits={}, std::shared_ptr< std::pmr::memory_resource > buffers={}, const diagnostics::services &destinations={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b661158bfe7bf61b47b2c0bb216a7e8f5484227f/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L140)

Own an immutable catalog and persistent I/O thread while borrowing a pool that must outlive draining.

- **jobs**: Application-owned pool that must outlive accepted streamer work and draining.

- **catalog**: Immutable logical source registrations; memory aliases must remain immutable.

- **limits**: Positive per-read and in-flight request budgets.

- **buffers**: Optional shared thread-safe payload allocator; retained outputs keep it alive. Null selects new/delete.

- **destinations**: Optional retained logging and CPU/async profiling endpoints.

<a name="classatlas_1_1streaming_1_1asset__streamer_1a2db72aeec3c9b9309b4527b01907ebec"></a>

### `~asset_streamer`

```cpp
atlas::streaming::asset_streamer::~asset_streamer()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b661158bfe7bf61b47b2c0bb216a7e8f5484227f/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L145)

Drain accepted work and release persistent resources; callers must obey the enclosing coordinator/lifetime contract.

<a name="classatlas_1_1streaming_1_1asset__streamer_1a1e5d460843072b6e382bb6b805701356"></a>

### `asset_streamer`

```cpp
atlas::streaming::asset_streamer::asset_streamer(const asset_streamer &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b661158bfe7bf61b47b2c0bb216a7e8f5484227f/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L148)

Own an immutable catalog and persistent I/O thread while borrowing a pool that must outlive draining.

<a name="classatlas_1_1streaming_1_1asset__streamer_1ad5741e5e8113c323459a73b1bc95c64d"></a>

### `operator=`

```cpp
asset_streamer & atlas::streaming::asset_streamer::operator=(const asset_streamer &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b661158bfe7bf61b47b2c0bb216a7e8f5484227f/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L150)

Disable copy construction/assignment to preserve unique lifecycle ownership.

<a name="classatlas_1_1streaming_1_1asset__streamer_1a02bd9db3747bee3c851da13132289572"></a>

### `asset_streamer`

```cpp
atlas::streaming::asset_streamer::asset_streamer(asset_streamer &&)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b661158bfe7bf61b47b2c0bb216a7e8f5484227f/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L153)

Own an immutable catalog and persistent I/O thread while borrowing a pool that must outlive draining.

<a name="classatlas_1_1streaming_1_1asset__streamer_1a1fe715739e7e2253325d3ca7a1beb7bb"></a>

### `operator=`

```cpp
asset_streamer & atlas::streaming::asset_streamer::operator=(asset_streamer &&)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b661158bfe7bf61b47b2c0bb216a7e8f5484227f/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L155)

Disable move construction/assignment to preserve unique lifecycle ownership.

<a name="classatlas_1_1streaming_1_1asset__streamer_1ab958f300b5309fda521b3500b3704fd3"></a>

### `read`

```cpp
std::future< void > atlas::streaming::asset_streamer::read(read_request request, read_completion completion, read_options options={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b661158bfe7bf61b47b2c0bb216a7e8f5484227f/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L159)

The future observes callback completion/errors; wait only on coordinators. Accepted source/read failures reach the callback as exception_ptr.

<a name="classatlas_1_1streaming_1_1asset__streamer_1a71bffbcd609c907a5a3e6beedf0341fa"></a>

### `statistics`

```cpp
streamer_statistics atlas::streaming::asset_streamer::statistics() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b661158bfe7bf61b47b2c0bb216a7e8f5484227f/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L162)

Return thread-safe observational admission, allocation and scheduling counters.

<a name="classatlas_1_1streaming_1_1asset__streamer_1a42d08b20262f0bf266b08c86fc06aa1f"></a>

### `shutdown`

```cpp
void atlas::streaming::asset_streamer::shutdown()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b661158bfe7bf61b47b2c0bb216a7e8f5484227f/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L165)

On the creating coordinator, reject new reads, drain accepted callbacks and join I/O before destroying storage.

