# atlas::render_host

[Library index](library-render_host)

[Source](https://github.com/ocarizr/atlas-ui/blob/5c07384a6b7cfe6d12b67ce0882121deaa98009b/libs/render_host/include/atlas/render_host/render_loop.hpp#L10)



- [atlas::render_host::frame_payload](api-render_host-classatlas_1_1render__host_1_1frame__payload)

- [atlas::render_host::frame_snapshot](api-render_host-structatlas_1_1render__host_1_1frame__snapshot)

- [atlas::render_host::frame_handler](api-render_host-classatlas_1_1render__host_1_1frame__handler)

- [atlas::render_host::loop_options](api-render_host-structatlas_1_1render__host_1_1loop__options)

- [atlas::render_host::loop_statistics](api-render_host-structatlas_1_1render__host_1_1loop__statistics)

- [atlas::render_host::render_loop](api-render_host-classatlas_1_1render__host_1_1render__loop)

## Typedef

<a name="render__loop_8hpp_1a658f28574aa793de56c3594236e8e16a"></a>

### `frame_factory`

```cpp
using atlas::render_host::frame_factory = 
std::function<std::unique_ptr<frame_handler>()>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5c07384a6b7cfe6d12b67ce0882121deaa98009b/libs/render_host/include/atlas/render_host/render_loop.hpp#L41)

Runs on the render thread.

