# atlas::render_host::frame_handler

[Library index](library-render_host)

[Source](https://github.com/ocarizr/atlas-ui/blob/cc6be3677d19ca86814b05cf182e2fc0c32450f8/libs/render_host/include/atlas/render_host/render_loop.hpp#L29)

Render-thread object created, called and destroyed on that same coordinator.

## Public Func

<a name="classatlas_1_1render__host_1_1frame__handler_1a7e92063a2dd3496d5bd26a62e0805145"></a>

### `~frame_handler`

```cpp
virtual atlas::render_host::frame_handler::~frame_handler()=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cc6be3677d19ca86814b05cf182e2fc0c32450f8/libs/render_host/include/atlas/render_host/render_loop.hpp#L32)

Release graphics before the native window owner exits.

<a name="classatlas_1_1render__host_1_1frame__handler_1a18cf45de82cd31f671b293e085cb4315"></a>

### `render`

```cpp
virtual void atlas::render_host::frame_handler::render(const frame_snapshot &frame)=0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cc6be3677d19ca86814b05cf182e2fc0c32450f8/libs/render_host/include/atlas/render_host/render_loop.hpp#L34)

Consume one immutable snapshot in FIFO order.

<a name="classatlas_1_1render__host_1_1frame__handler_1a0bcc98e916080cc48245df0a5dd33b7a"></a>

### `shutdown`

```cpp
virtual void atlas::render_host::frame_handler::shutdown()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cc6be3677d19ca86814b05cf182e2fc0c32450f8/libs/render_host/include/atlas/render_host/render_loop.hpp#L36)

Drain/validate graphics before handler destruction; may report failure.

