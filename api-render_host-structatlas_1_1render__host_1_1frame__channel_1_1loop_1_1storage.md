# atlas::render_host::frame_channel::loop::storage

[Library index](library-render_host)

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/render_host/include/atlas/render_host/render_loop.hpp#L192)

The only storage shared with the worker is the fixed ring of typed snapshots.

## Public Attrib

<a name="structatlas_1_1render__host_1_1frame__channel_1_1loop_1_1storage_1acdf77690118eaaa3f4b1944ad0cf4efc"></a>

### `create`

```cpp
factory atlas::render_host::frame_channel< packet >::loop::storage::create
```

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/render_host/include/atlas/render_host/render_loop.hpp#L233)

Invoked once.

<a name="structatlas_1_1render__host_1_1frame__channel_1_1loop_1_1storage_1ae3b694d2b6733ba0b9adbe703c056f21"></a>

### `consumer`

```cpp
std::unique_ptr<handler> atlas::render_host::frame_channel< packet >::loop::storage::consumer
```

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/render_host/include/atlas/render_host/render_loop.hpp#L234)

Worker owned.

<a name="structatlas_1_1render__host_1_1frame__channel_1_1loop_1_1storage_1a0acc2171cf559ca04dd8ed916e3e60fe"></a>

### `queue`

```cpp
std::vector<snapshot> atlas::render_host::frame_channel< packet >::loop::storage::queue
```

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/render_host/include/atlas/render_host/render_loop.hpp#L235)

Access slots only under the queue lock.

<a name="structatlas_1_1render__host_1_1frame__channel_1_1loop_1_1storage_1a4cde7058a4b41c4f6b82c59d1dcaa601"></a>

### `current`

```cpp
snapshot atlas::render_host::frame_channel< packet >::loop::storage::current
```

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/render_host/include/atlas/render_host/render_loop.hpp#L236)

Worker-owned executing frame.

## Public Func

<a name="structatlas_1_1render__host_1_1frame__channel_1_1loop_1_1storage_1a29ad5c10ef92240847fa86df5c572287"></a>

### `storage`

```cpp
atlas::render_host::frame_channel< packet >::loop::storage::storage(factory make)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/render_host/include/atlas/render_host/render_loop.hpp#L194)

Bind the matching handler factory.

<a name="structatlas_1_1render__host_1_1frame__channel_1_1loop_1_1storage_1ae828de3c690d92e6d1dd23a279a57eaa"></a>

### `initialize`

```cpp
bool atlas::render_host::frame_channel< packet >::loop::storage::initialize() override
```

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/render_host/include/atlas/render_host/render_loop.hpp#L198)

Retain factory captures through handler destruction.

<a name="structatlas_1_1render__host_1_1frame__channel_1_1loop_1_1storage_1a364f19434d0406ec73a8aa157a3ee1f0"></a>

### `take`

```cpp
std::uint64_t atlas::render_host::frame_channel< packet >::loop::storage::take(std::size_t index) noexcept override
```

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/render_host/include/atlas/render_host/render_loop.hpp#L204)

Free the slot before rendering.

<a name="structatlas_1_1render__host_1_1frame__channel_1_1loop_1_1storage_1a38df7d910d7e7cd95c77736e7fe13d54"></a>

### `render`

```cpp
void atlas::render_host::frame_channel< packet >::loop::storage::render() override
```

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/render_host/include/atlas/render_host/render_loop.hpp#L210)

Release the packet on return or unwinding.

<a name="structatlas_1_1render__host_1_1frame__channel_1_1loop_1_1storage_1ad250ba551405f8a06fb625755bc456f3"></a>

### `drain`

```cpp
void atlas::render_host::frame_channel< packet >::loop::storage::drain() override
```

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/render_host/include/atlas/render_host/render_loop.hpp#L216)

Drain thread-affine work.

<a name="structatlas_1_1render__host_1_1frame__channel_1_1loop_1_1storage_1ae370069884532de5053823a36b9d9cf6"></a>

### `shutdown`

```cpp
void atlas::render_host::frame_channel< packet >::loop::storage::shutdown() override
```

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/render_host/include/atlas/render_host/render_loop.hpp#L221)

Finalize before handler destruction.

<a name="structatlas_1_1render__host_1_1frame__channel_1_1loop_1_1storage_1a10b77793929dd52a85be34e356650691"></a>

### `clear`

```cpp
void atlas::render_host::frame_channel< packet >::loop::storage::clear() noexcept override
```

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/render_host/include/atlas/render_host/render_loop.hpp#L226)

Called only after admission closes, outside all queue locks.

