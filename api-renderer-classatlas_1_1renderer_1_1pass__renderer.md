# atlas::renderer::pass_renderer

[Library index](library-renderer)

[Source](https://github.com/ocarizr/atlas-ui/blob/1b7011df0ad2ff137ef1b194b4108bcd2998ec91/libs/renderer/include/atlas/renderer/passes.hpp#L151)

Device-coordinator pass execution retaining resources through queue completion.

## Public Func

<a name="classatlas_1_1renderer_1_1pass__renderer_1a6d3e666f812fb300cc014eada9bd6d36"></a>

### `pass_renderer`

```cpp
atlas::renderer::pass_renderer::pass_renderer(resource_store &resources, pass_limits limits={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/1b7011df0ad2ff137ef1b194b4108bcd2998ec91/libs/renderer/include/atlas/renderer/passes.hpp#L154)

Retain store state.

<a name="classatlas_1_1renderer_1_1pass__renderer_1afe7d256cff68e8046a982be7c1baa53a"></a>

### `~pass_renderer`

```cpp
atlas::renderer::pass_renderer::~pass_renderer()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/1b7011df0ad2ff137ef1b194b4108bcd2998ec91/libs/renderer/include/atlas/renderer/passes.hpp#L156)

Drain before releasing native pipelines and command storage.

<a name="classatlas_1_1renderer_1_1pass__renderer_1ab1810ffbeca8ab71bc87f143c1054cbf"></a>

### `pass_renderer`

```cpp
atlas::renderer::pass_renderer::pass_renderer(const pass_renderer &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/1b7011df0ad2ff137ef1b194b4108bcd2998ec91/libs/renderer/include/atlas/renderer/passes.hpp#L157)

Unique coordinator ownership.

<a name="classatlas_1_1renderer_1_1pass__renderer_1a44bb1e8a037b60d4de8115c4d2af8f90"></a>

### `operator=`

```cpp
pass_renderer & atlas::renderer::pass_renderer::operator=(const pass_renderer &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/1b7011df0ad2ff137ef1b194b4108bcd2998ec91/libs/renderer/include/atlas/renderer/passes.hpp#L158)

Unique pipeline identity.

<a name="classatlas_1_1renderer_1_1pass__renderer_1a71740efe8f582f5ff1f4c712be3ac544"></a>

### `create_pipeline`

```cpp
pipeline_handle atlas::renderer::pass_renderer::create_pipeline(const pipeline_description &description)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/1b7011df0ad2ff137ef1b194b4108bcd2998ec91/libs/renderer/include/atlas/renderer/passes.hpp#L160)

Compile before publishing.

<a name="classatlas_1_1renderer_1_1pass__renderer_1a53d0930d758df52d99fb87854ef0a29f"></a>

### `release`

```cpp
void atlas::renderer::pass_renderer::release(pipeline_handle pipeline)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/1b7011df0ad2ff137ef1b194b4108bcd2998ec91/libs/renderer/include/atlas/renderer/passes.hpp#L161)

Invalidate now, reclaim after its last fence.

<a name="classatlas_1_1renderer_1_1pass__renderer_1a4665ad4b4216ff810b2c190a1b593d0c"></a>

### `collect`

```cpp
void atlas::renderer::pass_renderer::collect()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/1b7011df0ad2ff137ef1b194b4108bcd2998ec91/libs/renderer/include/atlas/renderer/passes.hpp#L162)

Reclaim completed pipeline and command storage without waiting.

<a name="classatlas_1_1renderer_1_1pass__renderer_1a88a1e27ca45bd65d992c56a28940890f"></a>

### `submit`

```cpp
completion_token atlas::renderer::pass_renderer::submit(const frame_plan &frame)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/1b7011df0ad2ff137ef1b194b4108bcd2998ec91/libs/renderer/include/atlas/renderer/passes.hpp#L164)

Validate the whole frame before executing.

<a name="classatlas_1_1renderer_1_1pass__renderer_1a24ed87ad2b1ba8981470e0e8d3cbac5e"></a>

### `submit`

```cpp
completion_token atlas::renderer::pass_renderer::submit(const frame_plan &frame, recording_executor &executor, recording_options options={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/1b7011df0ad2ff137ef1b194b4108bcd2998ec91/libs/renderer/include/atlas/renderer/passes.hpp#L166)

Join coarse batches before stable GPU submission.

<a name="classatlas_1_1renderer_1_1pass__renderer_1ad1084fed173ef560920d671721ce8984"></a>

### `last_recording`

```cpp
recording_statistics atlas::renderer::pass_renderer::last_recording() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/1b7011df0ad2ff137ef1b194b4108bcd2998ec91/libs/renderer/include/atlas/renderer/passes.hpp#L168)

Last successful recording, coordinator only.

<a name="classatlas_1_1renderer_1_1pass__renderer_1aa05a08772272feafdb4c4c972edeb7ae"></a>

### `gpu_timing`

```cpp
gpu_timing_statistics atlas::renderer::pass_renderer::gpu_timing() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/1b7011df0ad2ff137ef1b194b4108bcd2998ec91/libs/renderer/include/atlas/renderer/passes.hpp#L170)

Completed GPU timestamps; collect after fences complete.

