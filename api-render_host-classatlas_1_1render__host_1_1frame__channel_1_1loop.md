# atlas::render_host::frame_channel::loop

[Library index](library-render_host)

[Source](https://github.com/ocarizr/atlas-ui/blob/e645b366565e5da2d874fe644269752527de69f0/libs/render_host/include/atlas/render_host/render_loop.hpp#L99)

Main-owned bounded FIFO with one persistent render thread.

- [atlas::render_host::frame_channel::loop::storage](api-render_host-structatlas_1_1render__host_1_1frame__channel_1_1loop_1_1storage)

## Public Func

<a name="classatlas_1_1render__host_1_1frame__channel_1_1loop_1a36d63656cc80d2f7c274213305d3165a"></a>

### `loop`

```cpp
atlas::render_host::frame_channel< packet >::loop::loop(factory create, loop_options options={}, diagnostics::services destinations={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e645b366565e5da2d874fe644269752527de69f0/libs/render_host/include/atlas/render_host/render_loop.hpp#L102)

Validate limits and allocate all slots before starting the worker.

<a name="classatlas_1_1render__host_1_1frame__channel_1_1loop_1ab70b3b50caab1ab28fe2fec5e744d606"></a>

### `loop`

```cpp
atlas::render_host::frame_channel< packet >::loop::loop(const loop &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e645b366565e5da2d874fe644269752527de69f0/libs/render_host/include/atlas/render_host/render_loop.hpp#L111)

One main-thread lifecycle owner.

<a name="classatlas_1_1render__host_1_1frame__channel_1_1loop_1a4ff6aaa1cba7e73da1bc0659c9009bab"></a>

### `operator=`

```cpp
loop & atlas::render_host::frame_channel< packet >::loop::operator=(const loop &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e645b366565e5da2d874fe644269752527de69f0/libs/render_host/include/atlas/render_host/render_loop.hpp#L112)

Storage must stay at a stable address.

<a name="classatlas_1_1render__host_1_1frame__channel_1_1loop_1a8af3bd3c5c0a632eb72c99de37ad0896"></a>

### `try_submit`

```cpp
bool atlas::render_host::frame_channel< packet >::loop::try_submit(snapshot frame)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e645b366565e5da2d874fe644269752527de69f0/libs/render_host/include/atlas/render_host/render_loop.hpp#L114)

Store synchronously without allocating or retaining a callback on rejection.

<a name="classatlas_1_1render__host_1_1frame__channel_1_1loop_1ae53ad8d58ae0d093d81935484f324658"></a>

### `request_stop`

```cpp
void atlas::render_host::frame_channel< packet >::loop::request_stop()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e645b366565e5da2d874fe644269752527de69f0/libs/render_host/include/atlas/render_host/render_loop.hpp#L123)

Close admission and drain accepted frames.

<a name="classatlas_1_1render__host_1_1frame__channel_1_1loop_1a35c134fb4f9ac294470957e74e8151d6"></a>

### `finished`

```cpp
bool atlas::render_host::frame_channel< packet >::loop::finished() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e645b366565e5da2d874fe644269752527de69f0/libs/render_host/include/atlas/render_host/render_loop.hpp#L128)

Published after worker cleanup.

<a name="classatlas_1_1render__host_1_1frame__channel_1_1loop_1a6f7bc87fb765944d2160300e69c6c667"></a>

### `stop_and_join`

```cpp
void atlas::render_host::frame_channel< packet >::loop::stop_and_join(const std::function< void()> &pump)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e645b366565e5da2d874fe644269752527de69f0/libs/render_host/include/atlas/render_host/render_loop.hpp#L133)

Keep pumping native events, join and propagate the original failure.

<a name="classatlas_1_1render__host_1_1frame__channel_1_1loop_1a0071e585be7b168646398c56562acf1f"></a>

### `statistics`

```cpp
loop_statistics atlas::render_host::frame_channel< packet >::loop::statistics() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e645b366565e5da2d874fe644269752527de69f0/libs/render_host/include/atlas/render_host/render_loop.hpp#L138)

Observe queue bounds and processing outcomes.

