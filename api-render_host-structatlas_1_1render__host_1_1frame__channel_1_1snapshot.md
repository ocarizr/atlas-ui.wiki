# atlas::render_host::frame_channel::snapshot

[Library index](library-render_host)

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/render_host/include/atlas/render_host/render_loop.hpp#L110)

Main-thread values with optional content safe to destroy on either handoff thread.

## Public Attrib

<a name="structatlas_1_1render__host_1_1frame__channel_1_1snapshot_1a91d0a3f9e4a98f7c41e46b982161b307"></a>

### `id`

```cpp
std::uint64_t atlas::render_host::frame_channel< packet >::snapshot::id = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/render_host/include/atlas/render_host/render_loop.hpp#L112)

Positive increasing identity.

<a name="structatlas_1_1render__host_1_1frame__channel_1_1snapshot_1ad6f6db393c65d0ba4aaaa2cfc7976f1e"></a>

### `window`

```cpp
window::window_state atlas::render_host::frame_channel< packet >::snapshot::window
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/render_host/include/atlas/render_host/render_loop.hpp#L113)

Dimensions, visibility and close state.

<a name="structatlas_1_1render__host_1_1frame__channel_1_1snapshot_1ac08ddc35bb1e02f32f7c2878f27095e0"></a>

### `content`

```cpp
std::shared_ptr<const packet> atlas::render_host::frame_channel< packet >::snapshot::content {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/render_host/include/atlas/render_host/render_loop.hpp#L114)

Immutable through consumption or discard.

