# atlas::streaming::read_failure

[Library index](library-streaming)

[Source](https://github.com/ocarizr/atlas-ui/blob/f851d3ff3b46e6619001b4cf0945ef368be1c99c/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L175)

Typed acquisition failure with a private compatibility cause for legacy consumers.

## Public Attrib

<a name="classatlas_1_1streaming_1_1read__failure_1a7cf4813cc73cba8cf713a503878bc66f"></a>

### `code`

```cpp
read_errc atlas::streaming::read_failure::code
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f851d3ff3b46e6619001b4cf0945ef368be1c99c/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L178)

Acquisition category.

## Friend

<a name="classatlas_1_1streaming_1_1read__failure_1a5ce199ab6a00a32a6228568cfc658b5f"></a>

### `detail::backend_access`

```cpp
friend struct detail::backend_access
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f851d3ff3b46e6619001b4cf0945ef368be1c99c/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L183)



<a name="classatlas_1_1streaming_1_1read__failure_1af8d28e9b4c00c572dbd64bd6084a9fa9"></a>

### `detail::streamer_state`

```cpp
friend struct detail::streamer_state
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f851d3ff3b46e6619001b4cf0945ef368be1c99c/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L184)



## Public Func

<a name="classatlas_1_1streaming_1_1read__failure_1aa53c7c819dd0daf6b175d6ac38bb13ec"></a>

### `rethrow`

```cpp
void atlas::streaming::read_failure::rethrow() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f851d3ff3b46e6619001b4cf0945ef368be1c99c/libs/streaming/include/atlas/streaming/asset_streamer.hpp#L180)

Preserve the original error for callers still translating via exceptions.

