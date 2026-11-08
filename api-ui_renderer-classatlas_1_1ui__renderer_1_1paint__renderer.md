# atlas::ui_renderer::paint_renderer

[Library index](library-ui_renderer)

[Source](https://github.com/ocarizr/atlas-ui/blob/33a2874c1aac573795139727063a7b3e19b54667/libs/ui_renderer/include/atlas/ui_renderer/paint_renderer.hpp#L28)

Rectangular masks use outward-rounded physical scissor boundaries.

## Public Func

<a name="classatlas_1_1ui__renderer_1_1paint__renderer_1ab0ac5b0a2650603359755d35f6dba27d"></a>

### `paint_renderer`

```cpp
atlas::ui_renderer::paint_renderer::paint_renderer(renderer::resource_store &resources, renderer::pass_renderer &passes, std::shared_ptr< std::pmr::memory_resource > memory={}, diagnostics::services destinations={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/33a2874c1aac573795139727063a7b3e19b54667/libs/ui_renderer/include/atlas/ui_renderer/paint_renderer.hpp#L31)

Create two reusable pipelines.

<a name="classatlas_1_1ui__renderer_1_1paint__renderer_1ad725c6353b4ca0427f7705ee832f76dc"></a>

### `~paint_renderer`

```cpp
atlas::ui_renderer::paint_renderer::~paint_renderer()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/33a2874c1aac573795139727063a7b3e19b54667/libs/ui_renderer/include/atlas/ui_renderer/paint_renderer.hpp#L34)

Release pipeline handles on the creating GPU coordinator.

<a name="classatlas_1_1ui__renderer_1_1paint__renderer_1ad997343545a3fb1c4c4636729f5d7394"></a>

### `paint_renderer`

```cpp
atlas::ui_renderer::paint_renderer::paint_renderer(const paint_renderer &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/33a2874c1aac573795139727063a7b3e19b54667/libs/ui_renderer/include/atlas/ui_renderer/paint_renderer.hpp#L35)

Unique pipeline ownership.

<a name="classatlas_1_1ui__renderer_1_1paint__renderer_1a2d9636b375e0e978714ddc84a10b23a6"></a>

### `operator=`

```cpp
paint_renderer & atlas::ui_renderer::paint_renderer::operator=(const paint_renderer &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/33a2874c1aac573795139727063a7b3e19b54667/libs/ui_renderer/include/atlas/ui_renderer/paint_renderer.hpp#L36)

Never duplicate release.

<a name="classatlas_1_1ui__renderer_1_1paint__renderer_1a10c6fb6745d87be0c22d6ba656e3fe0b"></a>

### `submit`

```cpp
renderer::completion_token atlas::ui_renderer::paint_renderer::submit(const ui::paint_snapshot &snapshot, renderer::texture_handle target, renderer::surface_extent extent, std::span< const texture_binding > textures={}, renderer::recording_executor *recorder=nullptr)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/33a2874c1aac573795139727063a7b3e19b54667/libs/ui_renderer/include/atlas/ui_renderer/paint_renderer.hpp#L38)

Validate resident keys, batch adjacent compatible draws, upload and submit.

Validate all texture keys before upload, batch adjacent compatible draws, then submit.

<a name="classatlas_1_1ui__renderer_1_1paint__renderer_1a2e7778cfcd45c2ae7a2818993e4ede96"></a>

### `last_draws`

```cpp
std::size_t atlas::ui_renderer::paint_renderer::last_draws() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/33a2874c1aac573795139727063a7b3e19b54667/libs/ui_renderer/include/atlas/ui_renderer/paint_renderer.hpp#L44)

Successful submitted batches, not source quad count.

