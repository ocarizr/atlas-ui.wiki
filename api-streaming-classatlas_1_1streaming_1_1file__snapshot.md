# atlas::streaming::file_snapshot

[Library index](library-streaming)

[Source](https://github.com/ocarizr/atlas-ui/blob/74a4bd9c6b2c8b2f97e9fdaac7795478f94f6b29/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L61)

One loose-file generation captured by the storage owner before publication.

## Friend

<a name="classatlas_1_1streaming_1_1file__snapshot_1ac07fd226f2d71f2f26e14527666e2bb3"></a>

### `detail::snapshot_access`

```cpp
friend struct detail::snapshot_access
```

[Source](https://github.com/ocarizr/atlas-ui/blob/74a4bd9c6b2c8b2f97e9fdaac7795478f94f6b29/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L80)



## Public Func

<a name="classatlas_1_1streaming_1_1file__snapshot_1aa9e6bbfda0c00be9da9dc88fa55d53d0"></a>

### `file_snapshot`

```cpp
atlas::streaming::file_snapshot::file_snapshot(const std::filesystem::path &path)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/74a4bd9c6b2c8b2f97e9fdaac7795478f94f6b29/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L65)

Capture a readable regular file or throw before accepting any work.

<a name="classatlas_1_1streaming_1_1file__snapshot_1a0ac090e9821372e453ca4663e245642f"></a>

### `file_snapshot`

```cpp
atlas::streaming::file_snapshot::file_snapshot(const file_snapshot &)=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/74a4bd9c6b2c8b2f97e9fdaac7795478f94f6b29/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L66)

Share ownership of the captured generation.

<a name="classatlas_1_1streaming_1_1file__snapshot_1a775e3ebbc60e0dfcc4c2f0bc81e5d3bd"></a>

### `operator=`

```cpp
file_snapshot & atlas::streaming::file_snapshot::operator=(const file_snapshot &)=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/74a4bd9c6b2c8b2f97e9fdaac7795478f94f6b29/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L67)

Retain another generation.

<a name="classatlas_1_1streaming_1_1file__snapshot_1a3a4158fe93087a9eb0c80380a1325014"></a>

### `validate`

```cpp
void atlas::streaming::file_snapshot::validate() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/74a4bd9c6b2c8b2f97e9fdaac7795478f94f6b29/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L71)

Recheck the registered path at coordinator publication, throwing on change or I/O failure.

<a name="classatlas_1_1streaming_1_1file__snapshot_1aa6b18689fa0cd06661f3969f17c0d650"></a>

### `size`

```cpp
std::uint64_t atlas::streaming::file_snapshot::size() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/74a4bd9c6b2c8b2f97e9fdaac7795478f94f6b29/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L74)

Exact extent of the captured generation.

