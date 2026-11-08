# atlas::renderer_content::content_loader

[Library index](library-renderer_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/33a2874c1aac573795139727063a7b3e19b54667/libs/renderer_content/include/atlas/renderer_content/loader.hpp#L67)

Stateless consumer orchestration; streamer and its application pool outlive accepted work.

## Public Func

<a name="classatlas_1_1renderer__content_1_1content__loader_1aaf2947871068ba40a72c114d7fa2ee1b"></a>

### `content_loader`

```cpp
atlas::renderer_content::content_loader::content_loader(streaming::asset_streamer &streamer, std::shared_ptr< const image_decoder > decoder, std::shared_ptr< std::pmr::memory_resource > memory={}, diagnostics::services destinations={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/33a2874c1aac573795139727063a7b3e19b54667/libs/renderer_content/include/atlas/renderer_content/loader.hpp#L70)

Borrow storage and retain reentrant decode/allocator services.

<a name="classatlas_1_1renderer__content_1_1content__loader_1afc934e115a849e959c5a96a63f010b36"></a>

### `read_image`

```cpp
image_request atlas::renderer_content::content_loader::read_image(streaming::read_request request, image_limits limits={}, jobs::job_priority priority=jobs::job_priority::background)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/33a2874c1aac573795139727063a7b3e19b54667/libs/renderer_content/include/atlas/renderer_content/loader.hpp#L75)

Admit one bounded image decode on ready delivery.

<a name="classatlas_1_1renderer__content_1_1content__loader_1ab5ccd916ecd9402770d701bd036509ad"></a>

### `read_shader`

```cpp
shader_request atlas::renderer_content::content_loader::read_shader(streaming::read_request request, jobs::job_priority priority=jobs::job_priority::background)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/33a2874c1aac573795139727063a7b3e19b54667/libs/renderer_content/include/atlas/renderer_content/loader.hpp#L80)

Read at most 1 MiB of trusted HLSL without resolving file includes.

