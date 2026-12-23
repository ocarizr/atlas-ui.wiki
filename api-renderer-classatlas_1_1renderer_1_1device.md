# atlas::renderer::device

[Library index](library-renderer)

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/renderer/include/atlas/renderer/renderer.hpp#L161)

One graphics queue and fence timeline, used exclusively on its creating thread.

## Friend

<a name="classatlas_1_1renderer_1_1device_1abc8ab9aad4c88bc60ade567b96bbaad5"></a>

### `detail::device_access`

```cpp
friend class detail::device_access
```

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/renderer/include/atlas/renderer/renderer.hpp#L184)



## Public Func

<a name="classatlas_1_1renderer_1_1device_1a67b650f4ba37438d11114d843e0d7f8a"></a>

### `device`

```cpp
atlas::renderer::device::device(device_options options={}, std::shared_ptr< std::pmr::memory_resource > memory={}, diagnostics::services destinations={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/renderer/include/atlas/renderer/renderer.hpp#L165)

Validate device options and retain the caller-selected CPU allocation resource.

<a name="classatlas_1_1renderer_1_1device_1ac4008649a8bf6f9a9a30fb5688d4d60e"></a>

### `~device`

```cpp
atlas::renderer::device::~device()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/renderer/include/atlas/renderer/renderer.hpp#L168)

Drain retained GPU work on the owner thread; device removal is terminal in phase one.

<a name="classatlas_1_1renderer_1_1device_1a78c61b0dd90cb14d501a0a4e8fef7217"></a>

### `device`

```cpp
atlas::renderer::device::device(const device &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/renderer/include/atlas/renderer/renderer.hpp#L171)

Preserve unique, thread-affine ownership; copying is forbidden.

<a name="classatlas_1_1renderer_1_1device_1aaa5007abc8ebd8ea90e5f8c028ac40b3"></a>

### `operator=`

```cpp
device & atlas::renderer::device::operator=(const device &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/renderer/include/atlas/renderer/renderer.hpp#L173)

Preserve unique, thread-affine ownership; copying is forbidden.

<a name="classatlas_1_1renderer_1_1device_1a61c5b4cc1acd7043ec5fe202956f771d"></a>

### `info`

```cpp
device_info atlas::renderer::device::info() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/renderer/include/atlas/renderer/renderer.hpp#L174)

Query adapter and validation state.

<a name="classatlas_1_1renderer_1_1device_1a9348524d2e070a8fa080ca3c364f3bfc"></a>

### `status`

```cpp
device_status atlas::renderer::device::status() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/renderer/include/atlas/renderer/renderer.hpp#L175)

Query terminal loss without throwing a [device_lost](api-renderer-classatlas_1_1renderer_1_1device__lost) exception.

<a name="classatlas_1_1renderer_1_1device_1a0bb8fd364efc659ca1d251868a1957ad"></a>

### `wait_idle`

```cpp
void atlas::renderer::device::wait_idle()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/renderer/include/atlas/renderer/renderer.hpp#L176)

Explicit coordinator sync point; never call from a worker job.

<a name="classatlas_1_1renderer_1_1device_1a1ab2973905699279731f9a34ba2a6ec2"></a>

### `debug_error_count`

```cpp
std::uint64_t atlas::renderer::device::debug_error_count() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/renderer/include/atlas/renderer/renderer.hpp#L177)

Count native error/corruption messages when validation is active.

