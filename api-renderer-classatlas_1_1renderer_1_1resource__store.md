# atlas::renderer::resource_store

[Library index](library-renderer)

[Source](https://github.com/ocarizr/atlas-ui/blob/e4b2ed206073306378dbd17dd5e5b0fdb80d351f/libs/renderer/include/atlas/renderer/resources.hpp#L105)

SDK-free resource registry; all calls/destruction belong to the device coordinator.

## Public Func

<a name="classatlas_1_1renderer_1_1resource__store_1acd7ad1b641d7ccaec7513fb76eb81c90"></a>

### `resource_store`

```cpp
atlas::renderer::resource_store::resource_store(device &graphics, resource_limits limits={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e4b2ed206073306378dbd17dd5e5b0fdb80d351f/libs/renderer/include/atlas/renderer/resources.hpp#L108)

Inherit PMR and diagnostics; retain native device lifetime.

<a name="classatlas_1_1renderer_1_1resource__store_1ae5b8f407c97c5104e3a1f8a625b7a295"></a>

### `~resource_store`

```cpp
atlas::renderer::resource_store::~resource_store()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e4b2ed206073306378dbd17dd5e5b0fdb80d351f/libs/renderer/include/atlas/renderer/resources.hpp#L111)

Drain before releasing any live or retired allocations/descriptors.

<a name="classatlas_1_1renderer_1_1resource__store_1ad35f2d32075302e9f588690b7c708d44"></a>

### `resource_store`

```cpp
atlas::renderer::resource_store::resource_store(const resource_store &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e4b2ed206073306378dbd17dd5e5b0fdb80d351f/libs/renderer/include/atlas/renderer/resources.hpp#L112)

One coordinator owns each registry.

<a name="classatlas_1_1renderer_1_1resource__store_1a2ae39c0987ae4b1efd9767e554767c5c"></a>

### `operator=`

```cpp
resource_store & atlas::renderer::resource_store::operator=(const resource_store &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e4b2ed206073306378dbd17dd5e5b0fdb80d351f/libs/renderer/include/atlas/renderer/resources.hpp#L113)

Registry identity is unique.

<a name="classatlas_1_1renderer_1_1resource__store_1a9a5032859cba9c8e87129582c8183cdc"></a>

### `create_buffer`

```cpp
buffer_handle atlas::renderer::resource_store::create_buffer(buffer_description description)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e4b2ed206073306378dbd17dd5e5b0fdb80d351f/libs/renderer/include/atlas/renderer/resources.hpp#L115)

Allocate a fresh uninitialized buffer.

<a name="classatlas_1_1renderer_1_1resource__store_1a99f06e1708eef10ab107ed4e0dcbe7f4"></a>

### `create_texture`

```cpp
texture_handle atlas::renderer::resource_store::create_texture(texture_description description)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e4b2ed206073306378dbd17dd5e5b0fdb80d351f/libs/renderer/include/atlas/renderer/resources.hpp#L117)

Allocate an uninitialized texture with the selected role.

<a name="classatlas_1_1renderer_1_1resource__store_1a1cf7e7091e1e3f1080f7d6019901c630"></a>

### `create_view`

```cpp
descriptor_handle atlas::renderer::resource_store::create_view(texture_handle texture)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e4b2ed206073306378dbd17dd5e5b0fdb80d351f/libs/renderer/include/atlas/renderer/resources.hpp#L120)

Allocate a texture SRV retaining its resource.

<a name="classatlas_1_1renderer_1_1resource__store_1a4999190742587f9fc5fd2723eaabefb9"></a>

### `upload`

```cpp
completion_token atlas::renderer::resource_store::upload(buffer_handle buffer, std::span< const std::byte > bytes)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e4b2ed206073306378dbd17dd5e5b0fdb80d351f/libs/renderer/include/atlas/renderer/resources.hpp#L121)

Snapshot an exact payload into retained GPU staging.

<a name="classatlas_1_1renderer_1_1resource__store_1a65b9c5e5aac477561a91984dcc288e0e"></a>

### `upload`

```cpp
completion_token atlas::renderer::resource_store::upload(texture_handle texture, std::span< const std::byte > rgba)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e4b2ed206073306378dbd17dd5e5b0fdb80d351f/libs/renderer/include/atlas/renderer/resources.hpp#L124)

Pack exact tight RGBA rows using native copy footprints.

<a name="classatlas_1_1renderer_1_1resource__store_1a4aff88fb0107b5d8e9df782bf818f1ed"></a>

### `transition`

```cpp
completion_token atlas::renderer::resource_store::transition(buffer_handle buffer, resource_state target)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e4b2ed206073306378dbd17dd5e5b0fdb80d351f/libs/renderer/include/atlas/renderer/resources.hpp#L128)

Schedule an explicit resource-state transition.

<a name="classatlas_1_1renderer_1_1resource__store_1ae1a10cd9d465444c332f2d6dd4480670"></a>

### `transition`

```cpp
completion_token atlas::renderer::resource_store::transition(texture_handle texture, resource_state target)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e4b2ed206073306378dbd17dd5e5b0fdb80d351f/libs/renderer/include/atlas/renderer/resources.hpp#L131)

Schedule an explicit resource-state transition.

<a name="classatlas_1_1renderer_1_1resource__store_1a067e46b03463ac295921afa5a0ffe801"></a>

### `mark_used`

```cpp
void atlas::renderer::resource_store::mark_used(buffer_handle buffer, completion_token after)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e4b2ed206073306378dbd17dd5e5b0fdb80d351f/libs/renderer/include/atlas/renderer/resources.hpp#L133)

Extend lifetime through a known device submission.

<a name="classatlas_1_1renderer_1_1resource__store_1a5d1ebc7c3d0239dbdac59d269e3c8304"></a>

### `mark_used`

```cpp
void atlas::renderer::resource_store::mark_used(texture_handle texture, completion_token after)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e4b2ed206073306378dbd17dd5e5b0fdb80d351f/libs/renderer/include/atlas/renderer/resources.hpp#L135)

Extend lifetime through a known device submission.

<a name="classatlas_1_1renderer_1_1resource__store_1af475f111ec5c041894fbc7d867e49ee7"></a>

### `mark_used`

```cpp
void atlas::renderer::resource_store::mark_used(descriptor_handle descriptor, completion_token after)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e4b2ed206073306378dbd17dd5e5b0fdb80d351f/libs/renderer/include/atlas/renderer/resources.hpp#L137)

Extend both view and underlying texture lifetime.

<a name="classatlas_1_1renderer_1_1resource__store_1a3fa6d5fa832973fcd5c6be7f6fe72799"></a>

### `release`

```cpp
void atlas::renderer::resource_store::release(buffer_handle buffer, completion_token after={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e4b2ed206073306378dbd17dd5e5b0fdb80d351f/libs/renderer/include/atlas/renderer/resources.hpp#L139)

Invalidate immediately; reclaim only after GPU completion.

<a name="classatlas_1_1renderer_1_1resource__store_1a3454f61cc120e2bdc87db798faebd7db"></a>

### `release`

```cpp
void atlas::renderer::resource_store::release(texture_handle texture, completion_token after={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e4b2ed206073306378dbd17dd5e5b0fdb80d351f/libs/renderer/include/atlas/renderer/resources.hpp#L143)

Views keep retired texture slots/allocations alive.

<a name="classatlas_1_1renderer_1_1resource__store_1a139e79651353e26638923f9706946564"></a>

### `release`

```cpp
void atlas::renderer::resource_store::release(descriptor_handle descriptor, completion_token after={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e4b2ed206073306378dbd17dd5e5b0fdb80d351f/libs/renderer/include/atlas/renderer/resources.hpp#L145)

Invalidate immediately; defer descriptor reuse.

<a name="classatlas_1_1renderer_1_1resource__store_1a68243d44a25df9138eae8eb1581aa814"></a>

### `ready`

```cpp
bool atlas::renderer::resource_store::ready(buffer_handle buffer) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e4b2ed206073306378dbd17dd5e5b0fdb80d351f/libs/renderer/include/atlas/renderer/resources.hpp#L147)

Whether a full initialization upload has completed.

<a name="classatlas_1_1renderer_1_1resource__store_1ad75e018fcc970dd30264a7fea0917760"></a>

### `ready`

```cpp
bool atlas::renderer::resource_store::ready(texture_handle texture) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e4b2ed206073306378dbd17dd5e5b0fdb80d351f/libs/renderer/include/atlas/renderer/resources.hpp#L148)

Whether an initialization upload or stored pass has completed.

<a name="classatlas_1_1renderer_1_1resource__store_1a426b440bb7128be7b443c76134923981"></a>

### `state`

```cpp
resource_state atlas::renderer::resource_store::state(buffer_handle buffer) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e4b2ed206073306378dbd17dd5e5b0fdb80d351f/libs/renderer/include/atlas/renderer/resources.hpp#L151)

Query scheduled state, not GPU completion.

<a name="classatlas_1_1renderer_1_1resource__store_1a86d2fa3eaa15cfbcf9a147e706ff473b"></a>

### `state`

```cpp
resource_state atlas::renderer::resource_store::state(texture_handle texture) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e4b2ed206073306378dbd17dd5e5b0fdb80d351f/libs/renderer/include/atlas/renderer/resources.hpp#L153)

Query scheduled state, not GPU completion.

<a name="classatlas_1_1renderer_1_1resource__store_1a4535f0d43892b900caef9cb61383092a"></a>

### `completed`

```cpp
bool atlas::renderer::resource_store::completed(completion_token token) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e4b2ed206073306378dbd17dd5e5b0fdb80d351f/libs/renderer/include/atlas/renderer/resources.hpp#L154)

Nonblocking fence observation.

<a name="classatlas_1_1renderer_1_1resource__store_1a042a35f5449c0fbe9fde316cdcbe6a68"></a>

### `wait`

```cpp
void atlas::renderer::resource_store::wait(completion_token token)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e4b2ed206073306378dbd17dd5e5b0fdb80d351f/libs/renderer/include/atlas/renderer/resources.hpp#L156)

Bounded coordinator-only wait, then reclaim completed work.

<a name="classatlas_1_1renderer_1_1resource__store_1a0c4cc81b87d356e141a36628aa638f4e"></a>

### `collect`

```cpp
void atlas::renderer::resource_store::collect()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e4b2ed206073306378dbd17dd5e5b0fdb80d351f/libs/renderer/include/atlas/renderer/resources.hpp#L157)

Reclaim completed staging, retired views and unreferenced retired resources without waiting.

<a name="classatlas_1_1renderer_1_1resource__store_1a3e975b73c09159851fae20744b6e4d1c"></a>

### `readback`

```cpp
std::vector< std::byte > atlas::renderer::resource_store::readback(buffer_handle buffer)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e4b2ed206073306378dbd17dd5e5b0fdb80d351f/libs/renderer/include/atlas/renderer/resources.hpp#L159)

Blocking diagnostic exact-byte readback of initialized data.

<a name="classatlas_1_1renderer_1_1resource__store_1a8b3b0f8f109b1d53fd035f8722984c9f"></a>

### `readback`

```cpp
std::vector< std::byte > atlas::renderer::resource_store::readback(texture_handle texture)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e4b2ed206073306378dbd17dd5e5b0fdb80d351f/libs/renderer/include/atlas/renderer/resources.hpp#L162)

Blocking diagnostic tight RGBA8 or D32 byte readback.

<a name="classatlas_1_1renderer_1_1resource__store_1ae2087a1acbba8734aba06b9ecfd89eea"></a>

### `statistics`

```cpp
resource_statistics atlas::renderer::resource_store::statistics() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e4b2ed206073306378dbd17dd5e5b0fdb80d351f/libs/renderer/include/atlas/renderer/resources.hpp#L164)

Observe bounded occupancy and native heap reservation.

