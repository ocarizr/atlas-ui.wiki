# atlas::render_host::detail::coordinator::transport

[Library index](library-render_host)

[Source](https://github.com/ocarizr/atlas-ui/blob/e645b366565e5da2d874fe644269752527de69f0/libs/render_host/include/atlas/render_host/render_loop.hpp#L46)

Worker operations on typed storage. No packet crosses this interface.

## Public Func

<a name="structatlas_1_1render__host_1_1detail_1_1coordinator_1_1transport_1a7692d90c040606e1c2e87093a709bb63"></a>

### `initialize`

```cpp
virtual bool atlas::render_host::detail::coordinator::transport::initialize()=0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e645b366565e5da2d874fe644269752527de69f0/libs/render_host/include/atlas/render_host/render_loop.hpp#L48)

Construct the handler on the worker.

<a name="structatlas_1_1render__host_1_1detail_1_1coordinator_1_1transport_1a0399e97ad581a171ff5e9780c67344a3"></a>

### `take`

```cpp
virtual void atlas::render_host::detail::coordinator::transport::take(std::size_t index) noexcept=0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e645b366565e5da2d874fe644269752527de69f0/libs/render_host/include/atlas/render_host/render_loop.hpp#L49)

Move out under the queue lock.

<a name="structatlas_1_1render__host_1_1detail_1_1coordinator_1_1transport_1acddf17408bb7c2833f244a4bc8f01071"></a>

### `render`

```cpp
virtual void atlas::render_host::detail::coordinator::transport::render()=0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e645b366565e5da2d874fe644269752527de69f0/libs/render_host/include/atlas/render_host/render_loop.hpp#L50)

Consume and release the current frame outside the lock.

<a name="structatlas_1_1render__host_1_1detail_1_1coordinator_1_1transport_1a9a21e82dcf14f3acb77d7dd8ce467787"></a>

### `shutdown`

```cpp
virtual void atlas::render_host::detail::coordinator::transport::shutdown()=0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e645b366565e5da2d874fe644269752527de69f0/libs/render_host/include/atlas/render_host/render_loop.hpp#L51)

Finish graphics work on the worker.

<a name="structatlas_1_1render__host_1_1detail_1_1coordinator_1_1transport_1a2e53084f944db08c11779bb0ca0aa67f"></a>

### `clear`

```cpp
virtual void atlas::render_host::detail::coordinator::transport::clear() noexcept=0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e645b366565e5da2d874fe644269752527de69f0/libs/render_host/include/atlas/render_host/render_loop.hpp#L52)

Destroy handler and abandoned packets before done.

## Protected Func

<a name="structatlas_1_1render__host_1_1detail_1_1coordinator_1_1transport_1af544cfe3e5e91ac4aa7cad3d97c03a68"></a>

### `~transport`

```cpp
atlas::render_host::detail::coordinator::transport::~transport()=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e645b366565e5da2d874fe644269752527de69f0/libs/render_host/include/atlas/render_host/render_loop.hpp#L54)

Owned directly by the typed loop.

