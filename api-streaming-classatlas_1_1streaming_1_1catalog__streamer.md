# atlas::streaming::catalog_streamer

[Library index](library-streaming)

[Source](https://github.com/ocarizr/atlas-ui/blob/19f5d67de0d532597144a7908d93982feee37331/libs/streaming/include/atlas/streaming/catalog_streamer.hpp#L98)

Immutable validated mapping and existing asynchronous storage ownership for one mount.

## Public Func

<a name="classatlas_1_1streaming_1_1catalog__streamer_1a0362565da28643080c117b2cdd70fc01"></a>

### `catalog_streamer`

```cpp
atlas::streaming::catalog_streamer::catalog_streamer(jobs::job_system &jobs, const assets::catalog &catalog, storage_mount storage, streamer_limits limits={}, std::shared_ptr< std::pmr::memory_resource > buffers={}, const diagnostics::services &sinks={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/19f5d67de0d532597144a7908d93982feee37331/libs/streaming/include/atlas/streaming/catalog_streamer.hpp#L102)

Validate the entire prepared mount before starting the storage worker.

<a name="classatlas_1_1streaming_1_1catalog__streamer_1a35162badcf9c2d4a49c2f2881d79fc0b"></a>

### `catalog_streamer`

```cpp
atlas::streaming::catalog_streamer::catalog_streamer(jobs::job_system &jobs, const bundle_mount &package, streamer_limits limits={}, std::shared_ptr< std::pmr::memory_resource > buffers={}, const diagnostics::services &sinks={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/19f5d67de0d532597144a7908d93982feee37331/libs/streaming/include/atlas/streaming/catalog_streamer.hpp#L107)

On the coordinator, acquire and validate a read-only package before publication.

<a name="classatlas_1_1streaming_1_1catalog__streamer_1a659734c7f7cc95e75f8b1e4df72bf54c"></a>

### `~catalog_streamer`

```cpp
atlas::streaming::catalog_streamer::~catalog_streamer()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/19f5d67de0d532597144a7908d93982feee37331/libs/streaming/include/atlas/streaming/catalog_streamer.hpp#L111)

Drain on the creating coordinator before releasing the job pool.

<a name="classatlas_1_1streaming_1_1catalog__streamer_1ae0c53f8e5a90d1d4c0869f1f98f9b879"></a>

### `catalog_streamer`

```cpp
atlas::streaming::catalog_streamer::catalog_streamer(const catalog_streamer &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/19f5d67de0d532597144a7908d93982feee37331/libs/streaming/include/atlas/streaming/catalog_streamer.hpp#L112)

One storage owner.

<a name="classatlas_1_1streaming_1_1catalog__streamer_1a08be3b297e27675505a15ea51248d208"></a>

### `operator=`

```cpp
catalog_streamer & atlas::streaming::catalog_streamer::operator=(const catalog_streamer &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/19f5d67de0d532597144a7908d93982feee37331/libs/streaming/include/atlas/streaming/catalog_streamer.hpp#L113)

Replace mounts explicitly.

<a name="classatlas_1_1streaming_1_1catalog__streamer_1a6dc65b55a5114468072a75d511822c78"></a>

### `describe`

```cpp
assets::asset_info atlas::streaming::catalog_streamer::describe(assets::asset_ref reference) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/19f5d67de0d532597144a7908d93982feee37331/libs/streaming/include/atlas/streaming/catalog_streamer.hpp#L116)

Resolve typed metadata without exposing a path or a backing key.

<a name="classatlas_1_1streaming_1_1catalog__streamer_1a970c18ed91cbebebb9a4dfcc9c650170"></a>

### `metadata`

```cpp
asset_metadata atlas::streaming::catalog_streamer::metadata(assets::asset_ref reference) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/19f5d67de0d532597144a7908d93982feee37331/libs/streaming/include/atlas/streaming/catalog_streamer.hpp#L118)

Resolve the mounted logical length and stamp without I/O or read admission.

<a name="classatlas_1_1streaming_1_1catalog__streamer_1a1eb04c3d91bbc4f94384eec299ce6130"></a>

### `is_prepared`

```cpp
bool atlas::streaming::catalog_streamer::is_prepared(assets::asset_ref reference) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/19f5d67de0d532597144a7908d93982feee37331/libs/streaming/include/atlas/streaming/catalog_streamer.hpp#L120)

Return whether the mounted payload uses the type's prepared representation.

<a name="classatlas_1_1streaming_1_1catalog__streamer_1ae6358b355ae7704acf1bee360808aaa9"></a>

### `stamp`

```cpp
read_stamp atlas::streaming::catalog_streamer::stamp(assets::asset_ref reference) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/19f5d67de0d532597144a7908d93982feee37331/libs/streaming/include/atlas/streaming/catalog_streamer.hpp#L122)

Capture typed revision and mount identity without acquiring payload bytes.

<a name="classatlas_1_1streaming_1_1catalog__streamer_1a1051f5ec3e46d75d19dfdd75d832411a"></a>

### `read`

```cpp
std::future< void > atlas::streaming::catalog_streamer::read(typed_read_request request, typed_read_completion completion, read_options options={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/19f5d67de0d532597144a7908d93982feee37331/libs/streaming/include/atlas/streaming/catalog_streamer.hpp#L124)

Validate logical range and revision before admitting the underlying read.

<a name="classatlas_1_1streaming_1_1catalog__streamer_1a34997a539f32a0ceeeefa265f9fe80fc"></a>

### `read_full`

```cpp
std::future< void > atlas::streaming::catalog_streamer::read_full(full_read_request request, typed_read_completion completion, read_options options={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/19f5d67de0d532597144a7908d93982feee37331/libs/streaming/include/atlas/streaming/catalog_streamer.hpp#L127)

Acquire the whole payload as one bounded, stamped read using the same quotas.

<a name="classatlas_1_1streaming_1_1catalog__streamer_1a0ac58b2ba00333c458e7a9e65ee200ad"></a>

### `accepts`

```cpp
bool atlas::streaming::catalog_streamer::accepts(read_stamp stamp) const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/19f5d67de0d532597144a7908d93982feee37331/libs/streaming/include/atlas/streaming/catalog_streamer.hpp#L130)

Check the stamp against the current mount on the resource publication owner.

<a name="classatlas_1_1streaming_1_1catalog__streamer_1a719d23fc6bd00308c81c168b99582066"></a>

### `statistics`

```cpp
streamer_statistics atlas::streaming::catalog_streamer::statistics() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/19f5d67de0d532597144a7908d93982feee37331/libs/streaming/include/atlas/streaming/catalog_streamer.hpp#L132)

Read admission, I/O and buffer accounting for this mount.

<a name="classatlas_1_1streaming_1_1catalog__streamer_1a9855754fce2f3dd84b9c1b40b0fbae16"></a>

### `shutdown`

```cpp
void atlas::streaming::catalog_streamer::shutdown()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/19f5d67de0d532597144a7908d93982feee37331/libs/streaming/include/atlas/streaming/catalog_streamer.hpp#L134)

Stop admission and drain accepted callbacks on the coordinator.

