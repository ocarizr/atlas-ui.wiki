# atlas::render_host::frame_channel

[Library index](library-render_host)

```cpp
template <class packet>
struct atlas::render_host::frame_channel
```

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/render_host/include/atlas/render_host/render_loop.hpp#L107)

One immutable CPU packet type per queue, factory and handler.

Producers and consumers agree on the packet before any frame is admitted.

- [atlas::render_host::frame_channel::snapshot](api-render_host-structatlas_1_1render__host_1_1frame__channel_1_1snapshot)

- [atlas::render_host::frame_channel::handler](api-render_host-classatlas_1_1render__host_1_1frame__channel_1_1handler)

- [atlas::render_host::frame_channel::loop](api-render_host-classatlas_1_1render__host_1_1frame__channel_1_1loop)

## Public Type

<a name="structatlas_1_1render__host_1_1frame__channel_1ab1c690dae6e7f8773a56e9ce87ae73d3"></a>

### `factory`

```cpp
using atlas::render_host::frame_channel< packet >::factory = std::function<std::unique_ptr<handler>()>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/render_host/include/atlas/render_host/render_loop.hpp#L133)

Runs on the render thread.

