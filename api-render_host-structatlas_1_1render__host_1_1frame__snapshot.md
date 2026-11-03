# atlas::render_host::frame_snapshot

[Library index](library-render_host)

[Source](https://github.com/ocarizr/atlas-ui/blob/92946b9b79da8f9f1a6ef88c16ccee9ad8204fa2/libs/render_host/include/atlas/render_host/render_loop.hpp#L20)

Main-thread value snapshot; consumers never access mutable application state implicitly.

## Public Attrib

<a name="structatlas_1_1render__host_1_1frame__snapshot_1ab80100caca3eccc220ea8b962ecbcfaa"></a>

### `id`

```cpp
std::uint64_t atlas::render_host::frame_snapshot::id = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/92946b9b79da8f9f1a6ef88c16ccee9ad8204fa2/libs/render_host/include/atlas/render_host/render_loop.hpp#L22)

Positive increasing identity assigned before admission.

<a name="structatlas_1_1render__host_1_1frame__snapshot_1aed4123b2bc89437ced5280d388124f18"></a>

### `window`

```cpp
window::window_state atlas::render_host::frame_snapshot::window
```

[Source](https://github.com/ocarizr/atlas-ui/blob/92946b9b79da8f9f1a6ef88c16ccee9ad8204fa2/libs/render_host/include/atlas/render_host/render_loop.hpp#L23)

Published dimensions, visibility and close state.

<a name="structatlas_1_1render__host_1_1frame__snapshot_1a4af0960db85ce6d864846fff9bff8eb7"></a>

### `content`

```cpp
std::shared_ptr<const frame_payload> atlas::render_host::frame_snapshot::content {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/92946b9b79da8f9f1a6ef88c16ccee9ad8204fa2/libs/render_host/include/atlas/render_host/render_loop.hpp#L25)

Optional immutable UI/world packet, retained through consumption.

