# atlas::render_host::detail::coordinator::transport

[Library index](library-render_host)

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/render_host/include/atlas/render_host/render_loop.hpp#L75)

Worker operations on typed storage. No packet crosses this interface.

## Public Func

<a name="structatlas_1_1render__host_1_1detail_1_1coordinator_1_1transport_1a7692d90c040606e1c2e87093a709bb63"></a>

### `initialize`

```cpp
virtual bool atlas::render_host::detail::coordinator::transport::initialize()=0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/render_host/include/atlas/render_host/render_loop.hpp#L77)

Construct the handler on the worker.

<a name="structatlas_1_1render__host_1_1detail_1_1coordinator_1_1transport_1af64721b98a1074e1a64ec6b516ff76a7"></a>

### `take`

```cpp
virtual std::uint64_t atlas::render_host::detail::coordinator::transport::take(std::size_t index) noexcept=0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/render_host/include/atlas/render_host/render_loop.hpp#L79)

Take and identify one frame.

<a name="structatlas_1_1render__host_1_1detail_1_1coordinator_1_1transport_1acddf17408bb7c2833f244a4bc8f01071"></a>

### `render`

```cpp
virtual void atlas::render_host::detail::coordinator::transport::render()=0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/render_host/include/atlas/render_host/render_loop.hpp#L80)

Consume and release the current frame outside the lock.

<a name="structatlas_1_1render__host_1_1detail_1_1coordinator_1_1transport_1a5b13bddc92607f085ccabf008acb8faa"></a>

### `drain`

```cpp
virtual void atlas::render_host::detail::coordinator::transport::drain()=0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/render_host/include/atlas/render_host/render_loop.hpp#L81)

Finish graphics work on the worker.

<a name="structatlas_1_1render__host_1_1detail_1_1coordinator_1_1transport_1a9a21e82dcf14f3acb77d7dd8ce467787"></a>

### `shutdown`

```cpp
virtual void atlas::render_host::detail::coordinator::transport::shutdown()=0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/render_host/include/atlas/render_host/render_loop.hpp#L82)

Final cleanup even after a failed drain.

<a name="structatlas_1_1render__host_1_1detail_1_1coordinator_1_1transport_1a2e53084f944db08c11779bb0ca0aa67f"></a>

### `clear`

```cpp
virtual void atlas::render_host::detail::coordinator::transport::clear() noexcept=0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/render_host/include/atlas/render_host/render_loop.hpp#L83)

Destroy handler and abandoned packets before done.

## Protected Func

<a name="structatlas_1_1render__host_1_1detail_1_1coordinator_1_1transport_1af544cfe3e5e91ac4aa7cad3d97c03a68"></a>

### `~transport`

```cpp
atlas::render_host::detail::coordinator::transport::~transport()=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/render_host/include/atlas/render_host/render_loop.hpp#L85)

Owned directly by the typed loop.

