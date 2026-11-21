# atlas::renderer_content

[Library index](library-renderer_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/dc3ebe9c7f1161c6782a7b282bb5e1c80e04f6ae/libs/renderer_content/include/atlas/renderer_content/gpu_content.hpp#L9)



- [atlas::renderer_content::content_loader](api-renderer_content-classatlas_1_1renderer__content_1_1content__loader)

- [atlas::renderer_content::content_request](api-renderer_content-classatlas_1_1renderer__content_1_1content__request)

- [atlas::renderer_content::content_result](api-renderer_content-structatlas_1_1renderer__content_1_1content__result)

- [atlas::renderer_content::image_data](api-renderer_content-structatlas_1_1renderer__content_1_1image__data)

- [atlas::renderer_content::image_decoder](api-renderer_content-classatlas_1_1renderer__content_1_1image__decoder)

- [atlas::renderer_content::image_limits](api-renderer_content-structatlas_1_1renderer__content_1_1image__limits)

- [atlas::renderer_content::pipeline_cache](api-renderer_content-classatlas_1_1renderer__content_1_1pipeline__cache)

- [atlas::renderer_content::texture_binding](api-renderer_content-structatlas_1_1renderer__content_1_1texture__binding)

- [atlas::renderer_content::texture_upload](api-renderer_content-classatlas_1_1renderer__content_1_1texture__upload)

## Typedef

<a name="loader_8hpp_1a4f091ce906fd8efd7042dfa7f87145f3"></a>

### `image_request`

```cpp
using atlas::renderer_content::image_request = content_request<std::shared_ptr<const image_data>>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/dc3ebe9c7f1161c6782a7b282bb5e1c80e04f6ae/libs/renderer_content/include/atlas/renderer_content/loader.hpp#L62)

Decoded image result.

<a name="loader_8hpp_1a1e90c4ecb5d8d175e97792360c4aab25"></a>

### `shader_request`

```cpp
using atlas::renderer_content::shader_request = content_request<std::string>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/dc3ebe9c7f1161c6782a7b282bb5e1c80e04f6ae/libs/renderer_content/include/atlas/renderer_content/loader.hpp#L63)

Bounded in-memory HLSL source result.

## Func

<a name="images_8hpp_1a4d3ae889a8e30a80afa7ed3c59a8d7fb"></a>

### `make_image_decoder`

```cpp
std::shared_ptr< const image_decoder > atlas::renderer_content::make_image_decoder()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/dc3ebe9c7f1161c6782a7b282bb5e1c80e04f6ae/libs/renderer_content/include/atlas/renderer_content/images.hpp#L47)

Select the native buffer-only decoder; SDK-free builds report unavailability.

