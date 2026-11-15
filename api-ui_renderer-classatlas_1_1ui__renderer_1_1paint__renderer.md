# atlas::ui_renderer::paint_renderer

[Library index](library-ui_renderer)

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/ui_renderer/include/atlas/ui_renderer/paint_renderer.hpp#L44)

Rectangular masks use outward-rounded physical scissor boundaries.

## Public Func

<a name="classatlas_1_1ui__renderer_1_1paint__renderer_1a773416aebd93add5e4952a702f065140"></a>

### `paint_renderer`

```cpp
atlas::ui_renderer::paint_renderer::paint_renderer(renderer::resource_store &resources, renderer::pass_renderer &passes, std::shared_ptr< std::pmr::memory_resource > memory={}, diagnostics::services destinations={}, renderer::texture_format color_format=renderer::texture_format::rgba8_unorm)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/ui_renderer/include/atlas/ui_renderer/paint_renderer.hpp#L48)

Create reusable pipelines for the selected attachment format.

<a name="classatlas_1_1ui__renderer_1_1paint__renderer_1ad725c6353b4ca0427f7705ee832f76dc"></a>

### `~paint_renderer`

```cpp
atlas::ui_renderer::paint_renderer::~paint_renderer()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/ui_renderer/include/atlas/ui_renderer/paint_renderer.hpp#L52)

Release pipeline handles on the creating GPU coordinator.

<a name="classatlas_1_1ui__renderer_1_1paint__renderer_1ad997343545a3fb1c4c4636729f5d7394"></a>

### `paint_renderer`

```cpp
atlas::ui_renderer::paint_renderer::paint_renderer(const paint_renderer &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/ui_renderer/include/atlas/ui_renderer/paint_renderer.hpp#L53)

Unique pipeline ownership.

<a name="classatlas_1_1ui__renderer_1_1paint__renderer_1a2d9636b375e0e978714ddc84a10b23a6"></a>

### `operator=`

```cpp
paint_renderer & atlas::ui_renderer::paint_renderer::operator=(const paint_renderer &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/ui_renderer/include/atlas/ui_renderer/paint_renderer.hpp#L54)

Never duplicate release.

<a name="classatlas_1_1ui__renderer_1_1paint__renderer_1a649e153bcfdb71728d6c5500b0f23640"></a>

### `register_shader`

```cpp
void atlas::ui_renderer::paint_renderer::register_shader(material_shader source)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/ui_renderer/include/atlas/ui_renderer/paint_renderer.hpp#L55)

Validate and publish a fresh immutable key.

<a name="classatlas_1_1ui__renderer_1_1paint__renderer_1ac836ce47748209cf8a0a67228abbdf8c"></a>

### `release_shader`

```cpp
void atlas::ui_renderer::paint_renderer::release_shader(std::uint64_t key)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/ui_renderer/include/atlas/ui_renderer/paint_renderer.hpp#L56)

Invalidate the key and fence-retire its pipeline.

<a name="classatlas_1_1ui__renderer_1_1paint__renderer_1a10c6fb6745d87be0c22d6ba656e3fe0b"></a>

### `submit`

```cpp
renderer::completion_token atlas::ui_renderer::paint_renderer::submit(const ui::paint_snapshot &snapshot, renderer::texture_handle target, renderer::surface_extent extent, std::span< const texture_binding > textures={}, renderer::recording_executor *recorder=nullptr)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/ui_renderer/include/atlas/ui_renderer/paint_renderer.hpp#L58)

Validate resident keys, batch adjacent compatible draws, upload and submit.

<a name="classatlas_1_1ui__renderer_1_1paint__renderer_1aca7ae8bd94183317bae57b1fb158235f"></a>

### `submit_quads`

```cpp
renderer::completion_token atlas::ui_renderer::paint_renderer::submit_quads(paint_list list, renderer::texture_handle target, renderer::surface_extent extent, std::span< const texture_binding > textures={}, renderer::recording_executor *recorder=nullptr)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/ui_renderer/include/atlas/ui_renderer/paint_renderer.hpp#L64)

Submit custom geometry through the same ordered quad and fence path.

<a name="classatlas_1_1ui__renderer_1_1paint__renderer_1a2e7778cfcd45c2ae7a2818993e4ede96"></a>

### `last_draws`

```cpp
std::size_t atlas::ui_renderer::paint_renderer::last_draws() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/ui_renderer/include/atlas/ui_renderer/paint_renderer.hpp#L68)

Successful submitted batches, not source quad count.

<a name="classatlas_1_1ui__renderer_1_1paint__renderer_1a88278cb2113fab7e9a83db576ac48b94"></a>

### `last_vertex_bytes`

```cpp
std::size_t atlas::ui_renderer::paint_renderer::last_vertex_bytes() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/ui_renderer/include/atlas/ui_renderer/paint_renderer.hpp#L69)

Vertex bytes uploaded by the last successful submit.

