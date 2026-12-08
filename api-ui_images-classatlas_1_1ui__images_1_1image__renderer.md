# atlas::ui_images::image_renderer

[Library index](library-ui_images)

[Source](https://github.com/ocarizr/atlas-ui/blob/164b50ed0ce944214cb80c35cf4772ad513522ba/libs/ui_images/include/atlas/ui_images/image_renderer.hpp#L41)

Missing, pending, failed, cancelled and deferred images render the resident fallback.

## Public Func

<a name="classatlas_1_1ui__images_1_1image__renderer_1a55bb4a11be3bbcc204f7bd00e35361ce"></a>

### `image_renderer`

```cpp
atlas::ui_images::image_renderer::image_renderer(renderer::resource_store &resources, renderer::pass_renderer &passes, residency_limits limits={}, std::shared_ptr< std::pmr::memory_resource > memory={}, diagnostics::services destinations={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/164b50ed0ce944214cb80c35cf4772ad513522ba/libs/ui_images/include/atlas/ui_images/image_renderer.hpp#L44)

Initialize one tiny gray fallback.

<a name="classatlas_1_1ui__images_1_1image__renderer_1ac9ef30dc1d5d39ab5bdf6ba291c926e4"></a>

### `~image_renderer`

```cpp
atlas::ui_images::image_renderer::~image_renderer()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/164b50ed0ce944214cb80c35cf4772ad513522ba/libs/ui_images/include/atlas/ui_images/image_renderer.hpp#L48)

Retire handles on their owning coordinator; borrowed services outlive it.

<a name="classatlas_1_1ui__images_1_1image__renderer_1ac85866accaf7ab39d054194454cd4386"></a>

### `image_renderer`

```cpp
atlas::ui_images::image_renderer::image_renderer(const image_renderer &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/164b50ed0ce944214cb80c35cf4772ad513522ba/libs/ui_images/include/atlas/ui_images/image_renderer.hpp#L50)

One owner tracks last-use fences.

<a name="classatlas_1_1ui__images_1_1image__renderer_1a3ea88e3ea738e4209ba044b6bc3e89db"></a>

### `operator=`

```cpp
image_renderer & atlas::ui_images::image_renderer::operator=(const image_renderer &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/164b50ed0ce944214cb80c35cf4772ad513522ba/libs/ui_images/include/atlas/ui_images/image_renderer.hpp#L51)

Never alias residency mutation.

<a name="classatlas_1_1ui__images_1_1image__renderer_1a38d12f672d3e73c9cc08c1a4a7a06fa4"></a>

### `collect`

```cpp
void atlas::ui_images::image_renderer::collect()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/164b50ed0ce944214cb80c35cf4772ad513522ba/libs/ui_images/include/atlas/ui_images/image_renderer.hpp#L52)

Nonblocking upload polling and fence-safe release of retired entries.

<a name="classatlas_1_1ui__images_1_1image__renderer_1aa8d39df666390ca334bf9b8364bc7a73"></a>

### `ready`

```cpp
bool atlas::ui_images::image_renderer::ready()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/164b50ed0ce944214cb80c35cf4772ad513522ba/libs/ui_images/include/atlas/ui_images/image_renderer.hpp#L53)

Whether the fallback is initialized; no CPU worker or GPU fence wait.

<a name="classatlas_1_1ui__images_1_1image__renderer_1aa49e66703b1131ce78671e1bd43885f1"></a>

### `submit`

```cpp
renderer::completion_token atlas::ui_images::image_renderer::submit(const frame_payload &frame, renderer::texture_handle target, renderer::surface_extent extent, renderer::recording_executor *recorder=nullptr)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/164b50ed0ce944214cb80c35cf4772ad513522ba/libs/ui_images/include/atlas/ui_images/image_renderer.hpp#L55)

Resolve image states and record every successfully submitted last-use fence.

Resolve requested paint keys, admit bounded uploads and automatically record last use.

<a name="classatlas_1_1ui__images_1_1image__renderer_1aad9cdc2227e240141da250dea41bdcec"></a>

### `statistics`

```cpp
residency_statistics atlas::ui_images::image_renderer::statistics() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/164b50ed0ce944214cb80c35cf4772ad513522ba/libs/ui_images/include/atlas/ui_images/image_renderer.hpp#L59)

Owner-only state, excluding external resources.

