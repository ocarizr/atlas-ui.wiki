# atlas::render_host::render_loop

[Library index](library-render_host)

[Source](https://github.com/ocarizr/atlas-ui/blob/55199d0e8ac2eb9d03d0d6c255abffa9973ec81c/libs/render_host/include/atlas/render_host/render_loop.hpp#L65)

Composition-owned persistent thread; no scheduler pool or global render singleton.

## Public Func

<a name="classatlas_1_1render__host_1_1render__loop_1aec415eaa74ed7ea6377c101478d478e8"></a>

### `render_loop`

```cpp
atlas::render_host::render_loop::render_loop(frame_factory factory, loop_options options={}, diagnostics::services destinations={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55199d0e8ac2eb9d03d0d6c255abffa9973ec81c/libs/render_host/include/atlas/render_host/render_loop.hpp#L68)

Validate limits before starting a persistent dedicated coordinator.

<a name="classatlas_1_1render__host_1_1render__loop_1a624942d2747ffddf37471ab3cbacb22a"></a>

### `~render_loop`

```cpp
atlas::render_host::render_loop::~render_loop()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55199d0e8ac2eb9d03d0d6c255abffa9973ec81c/libs/render_host/include/atlas/render_host/render_loop.hpp#L72)

Stop/join fallback; DXGI consumers must first stop_and_join with their message pump.

<a name="classatlas_1_1render__host_1_1render__loop_1aa0199c327c5f5663c4c20f780ad4f7e0"></a>

### `render_loop`

```cpp
atlas::render_host::render_loop::render_loop(const render_loop &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55199d0e8ac2eb9d03d0d6c255abffa9973ec81c/libs/render_host/include/atlas/render_host/render_loop.hpp#L74)

One main-thread lifecycle owner.

<a name="classatlas_1_1render__host_1_1render__loop_1a0b5f671ba40c38c606399d5ee7f3cf96"></a>

### `operator=`

```cpp
render_loop & atlas::render_host::render_loop::operator=(const render_loop &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55199d0e8ac2eb9d03d0d6c255abffa9973ec81c/libs/render_host/include/atlas/render_host/render_loop.hpp#L75)

No implicit thread ownership transfer.

<a name="classatlas_1_1render__host_1_1render__loop_1aa738e34dca4e3b1372754587538227d2"></a>

### `try_submit`

```cpp
bool atlas::render_host::render_loop::try_submit(frame_snapshot frame)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55199d0e8ac2eb9d03d0d6c255abffa9973ec81c/libs/render_host/include/atlas/render_host/render_loop.hpp#L76)

Nonblocking backpressure; never hold a lock across rendering.

<a name="classatlas_1_1render__host_1_1render__loop_1af0b8fac98fde0746a13aeeab965aeae9"></a>

### `request_stop`

```cpp
void atlas::render_host::render_loop::request_stop()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55199d0e8ac2eb9d03d0d6c255abffa9973ec81c/libs/render_host/include/atlas/render_host/render_loop.hpp#L78)

Close admission and drain already accepted frames.

<a name="classatlas_1_1render__host_1_1render__loop_1a1b5942c949a2e663efc3e23cf7ac7a5a"></a>

### `finished`

```cpp
bool atlas::render_host::render_loop::finished() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55199d0e8ac2eb9d03d0d6c255abffa9973ec81c/libs/render_host/include/atlas/render_host/render_loop.hpp#L79)

True only after handler/graphics destruction on the render thread.

<a name="classatlas_1_1render__host_1_1render__loop_1ad4bd9bbcbc5d619b89a599bd0a70ab9b"></a>

### `stop_and_join`

```cpp
void atlas::render_host::render_loop::stop_and_join(const std::function< void()> &pump)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55199d0e8ac2eb9d03d0d6c255abffa9973ec81c/libs/render_host/include/atlas/render_host/render_loop.hpp#L81)

Keep pumping until completion, join, then rethrow original failure.

<a name="classatlas_1_1render__host_1_1render__loop_1ac2b83c4419b0d81012bc5ac942f1e463"></a>

### `statistics`

```cpp
loop_statistics atlas::render_host::render_loop::statistics() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55199d0e8ac2eb9d03d0d6c255abffa9973ec81c/libs/render_host/include/atlas/render_host/render_loop.hpp#L83)

Observe queue bounds and processing outcomes.

