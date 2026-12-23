# atlas::render_host::frame_channel::handler

[Library index](library-render_host)

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/render_host/include/atlas/render_host/render_loop.hpp#L118)

Created, called and destroyed on the dedicated render thread.

## Public Func

<a name="classatlas_1_1render__host_1_1frame__channel_1_1handler_1a317b668ccef3d815fb96214940e4a67b"></a>

### `~handler`

```cpp
virtual atlas::render_host::frame_channel< packet >::handler::~handler()=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/render_host/include/atlas/render_host/render_loop.hpp#L121)

Release graphics before the native window owner exits.

<a name="classatlas_1_1render__host_1_1frame__channel_1_1handler_1a2b33e1c812b1b19c1a11305e81bcd1b6"></a>

### `render`

```cpp
virtual void atlas::render_host::frame_channel< packet >::handler::render(const snapshot &frame)=0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/render_host/include/atlas/render_host/render_loop.hpp#L122)

Consume one immutable snapshot.

<a name="classatlas_1_1render__host_1_1frame__channel_1_1handler_1a11d6f4829dc8a8d59fb5bf67d3baf02b"></a>

### `drain`

```cpp
virtual void atlas::render_host::frame_channel< packet >::handler::drain()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/render_host/include/atlas/render_host/render_loop.hpp#L124)

Wait for GPU work after the last frame, including after render failure.

<a name="classatlas_1_1render__host_1_1frame__channel_1_1handler_1a3ca8d81ed111e7be0aaa23994f9ee1b7"></a>

### `shutdown`

```cpp
virtual void atlas::render_host::frame_channel< packet >::handler::shutdown()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/render_host/include/atlas/render_host/render_loop.hpp#L128)

Final checks and cleanup even if drain failed. Never assume GPU completion here.

