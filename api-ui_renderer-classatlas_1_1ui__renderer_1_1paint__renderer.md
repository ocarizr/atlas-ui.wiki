# atlas::ui_renderer::paint_renderer

[Library index](library-ui_renderer)

[Source](https://github.com/ocarizr/atlas-ui/blob/9d1df00a2960dd64e57c4bbf74933ecb7db0883e/libs/ui_renderer/include/atlas/ui_renderer/paint_renderer.hpp#L35)

Rectangular masks use outward-rounded physical scissor boundaries.

## Public Func

<a name="classatlas_1_1ui__renderer_1_1paint__renderer_1ab0ac5b0a2650603359755d35f6dba27d"></a>

### `paint_renderer`

```cpp
atlas::ui_renderer::paint_renderer::paint_renderer(renderer::resource_store &resources, renderer::pass_renderer &passes, std::shared_ptr< std::pmr::memory_resource > memory={}, diagnostics::services destinations={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9d1df00a2960dd64e57c4bbf74933ecb7db0883e/libs/ui_renderer/include/atlas/ui_renderer/paint_renderer.hpp#L38)

Create two reusable pipelines.

<a name="classatlas_1_1ui__renderer_1_1paint__renderer_1ad725c6353b4ca0427f7705ee832f76dc"></a>

### `~paint_renderer`

```cpp
atlas::ui_renderer::paint_renderer::~paint_renderer()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9d1df00a2960dd64e57c4bbf74933ecb7db0883e/libs/ui_renderer/include/atlas/ui_renderer/paint_renderer.hpp#L41)

Release pipeline handles on the creating GPU coordinator.

<a name="classatlas_1_1ui__renderer_1_1paint__renderer_1ad997343545a3fb1c4c4636729f5d7394"></a>

### `paint_renderer`

```cpp
atlas::ui_renderer::paint_renderer::paint_renderer(const paint_renderer &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9d1df00a2960dd64e57c4bbf74933ecb7db0883e/libs/ui_renderer/include/atlas/ui_renderer/paint_renderer.hpp#L42)

Unique pipeline ownership.

<a name="classatlas_1_1ui__renderer_1_1paint__renderer_1a2d9636b375e0e978714ddc84a10b23a6"></a>

### `operator=`

```cpp
paint_renderer & atlas::ui_renderer::paint_renderer::operator=(const paint_renderer &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9d1df00a2960dd64e57c4bbf74933ecb7db0883e/libs/ui_renderer/include/atlas/ui_renderer/paint_renderer.hpp#L43)

Never duplicate release.

<a name="classatlas_1_1ui__renderer_1_1paint__renderer_1a10c6fb6745d87be0c22d6ba656e3fe0b"></a>

### `submit`

```cpp
renderer::completion_token atlas::ui_renderer::paint_renderer::submit(const ui::paint_snapshot &snapshot, renderer::texture_handle target, renderer::surface_extent extent, std::span< const texture_binding > textures={}, renderer::recording_executor *recorder=nullptr)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9d1df00a2960dd64e57c4bbf74933ecb7db0883e/libs/ui_renderer/include/atlas/ui_renderer/paint_renderer.hpp#L45)

Validate resident keys, batch adjacent compatible draws, upload and submit.

<a name="classatlas_1_1ui__renderer_1_1paint__renderer_1aca7ae8bd94183317bae57b1fb158235f"></a>

### `submit_quads`

```cpp
renderer::completion_token atlas::ui_renderer::paint_renderer::submit_quads(paint_list list, renderer::texture_handle target, renderer::surface_extent extent, std::span< const texture_binding > textures={}, renderer::recording_executor *recorder=nullptr)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9d1df00a2960dd64e57c4bbf74933ecb7db0883e/libs/ui_renderer/include/atlas/ui_renderer/paint_renderer.hpp#L51)

Submit custom geometry through the same ordered quad and fence path.

<a name="classatlas_1_1ui__renderer_1_1paint__renderer_1a2e7778cfcd45c2ae7a2818993e4ede96"></a>

### `last_draws`

```cpp
std::size_t atlas::ui_renderer::paint_renderer::last_draws() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9d1df00a2960dd64e57c4bbf74933ecb7db0883e/libs/ui_renderer/include/atlas/ui_renderer/paint_renderer.hpp#L55)

Successful submitted batches, not source quad count.

