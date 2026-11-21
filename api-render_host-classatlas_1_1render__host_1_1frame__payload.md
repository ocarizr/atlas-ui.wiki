# atlas::render_host::frame_payload

[Library index](library-render_host)

[Source](https://github.com/ocarizr/atlas-ui/blob/b661158bfe7bf61b47b2c0bb216a7e8f5484227f/libs/render_host/include/atlas/render_host/render_loop.hpp#L13)

Type-erased immutable CPU packet; destruction must be safe on either handoff thread.

## Public Func

<a name="classatlas_1_1render__host_1_1frame__payload_1a6cc24cb3c15548f8dc5047394b839f4f"></a>

### `~frame_payload`

```cpp
virtual atlas::render_host::frame_payload::~frame_payload()=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b661158bfe7bf61b47b2c0bb216a7e8f5484227f/libs/render_host/include/atlas/render_host/render_loop.hpp#L16)

Never own thread-affine graphics/window objects here.

