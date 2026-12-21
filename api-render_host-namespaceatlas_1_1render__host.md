# atlas::render_host

[Library index](library-render_host)

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/render_host/include/atlas/render_host/render_loop.hpp#L13)



- [atlas::render_host::loop_options](api-render_host-structatlas_1_1render__host_1_1loop__options)

- [atlas::render_host::loop_statistics](api-render_host-structatlas_1_1render__host_1_1loop__statistics)

- [atlas::render_host::frame_channel](api-render_host-structatlas_1_1render__host_1_1frame__channel)

- [atlas::render_host::empty_packet](api-render_host-structatlas_1_1render__host_1_1empty__packet)

## Typedef

<a name="render__loop_8hpp_1aeeb7bcfb8753c2e76b11194dc5e4bb5a"></a>

### `frame_snapshot`

```cpp
using atlas::render_host::frame_snapshot = frame_channel<empty_packet>::snapshot
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/render_host/include/atlas/render_host/render_loop.hpp#L196)

Window-only snapshot.

<a name="render__loop_8hpp_1ae3a69a451367d80b2d3429f3a3f12fb8"></a>

### `frame_handler`

```cpp
using atlas::render_host::frame_handler = frame_channel<empty_packet>::handler
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/render_host/include/atlas/render_host/render_loop.hpp#L197)

Window-only handler.

<a name="render__loop_8hpp_1aefe9f1f77f32e22494797e842c625264"></a>

### `frame_factory`

```cpp
using atlas::render_host::frame_factory = frame_channel<empty_packet>::factory
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/render_host/include/atlas/render_host/render_loop.hpp#L198)

Window-only factory.

<a name="render__loop_8hpp_1abf02fe5a8eb8412dfa6461e37650b647"></a>

### `render_loop`

```cpp
using atlas::render_host::render_loop = frame_channel<empty_packet>::loop
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/render_host/include/atlas/render_host/render_loop.hpp#L199)

Window-only coordinator.

