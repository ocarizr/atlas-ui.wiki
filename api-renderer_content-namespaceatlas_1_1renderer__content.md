# atlas::renderer_content

[Library index](library-renderer_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/f851d3ff3b46e6619001b4cf0945ef368be1c99c/libs/renderer_content/include/atlas/renderer_content/gpu_content.hpp#L9)



- [atlas::renderer_content::content_loader](api-renderer_content-classatlas_1_1renderer__content_1_1content__loader)

- [atlas::renderer_content::content_request](api-renderer_content-classatlas_1_1renderer__content_1_1content__request)

- [atlas::renderer_content::content_result](api-renderer_content-structatlas_1_1renderer__content_1_1content__result)

- [atlas::renderer_content::image_data](api-renderer_content-structatlas_1_1renderer__content_1_1image__data)

- [atlas::renderer_content::image_decoder](api-renderer_content-classatlas_1_1renderer__content_1_1image__decoder)

- [atlas::renderer_content::image_limits](api-renderer_content-structatlas_1_1renderer__content_1_1image__limits)

- [atlas::renderer_content::pipeline_cache](api-renderer_content-classatlas_1_1renderer__content_1_1pipeline__cache)

- [atlas::renderer_content::texture_binding](api-renderer_content-structatlas_1_1renderer__content_1_1texture__binding)

- [atlas::renderer_content::texture_upload](api-renderer_content-classatlas_1_1renderer__content_1_1texture__upload)

## Enum

<a name="images_8hpp_1aae30a41b29a83bf0c48f661b08f7c358"></a>

### `image_errc`

```cpp
image_errc
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f851d3ff3b46e6619001b4cf0945ef368be1c99c/libs/renderer_content/include/atlas/renderer_content/images.hpp#L13)

Portable decode policy and payload failures.

<a name="images_8hpp_1aae30a41b29a83bf0c48f661b08f7c358a2bdb4928901265f0714645f615a5e0fb"></a>

#### `invalid_limits`

Invalid decode policy.

<a name="images_8hpp_1aae30a41b29a83bf0c48f661b08f7c358ace120dfb98672cd2e57daad77db1d2b3"></a>

#### `empty_extent`

A dimension is zero.

<a name="images_8hpp_1aae30a41b29a83bf0c48f661b08f7c358aa3b78a9357eb8b1ecf2e59f11f348149"></a>

#### `over_budget`

Extent or decoded bytes exceed the budget.

<a name="images_8hpp_1aae30a41b29a83bf0c48f661b08f7c358abf91c7616dda7fa95471f025c2e85861"></a>

#### `storage_mismatch`

Storage is not exactly tight RGBA8.

## Typedef

<a name="images_8hpp_1a2f7b575def7c48f2ff8df3a44e6afb67"></a>

### `image_result`

```cpp
using atlas::renderer_content::image_result = result<void, image_errc>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f851d3ff3b46e6619001b4cf0945ef368be1c99c/libs/renderer_content/include/atlas/renderer_content/images.hpp#L20)

Allocation-free payload check.

<a name="loader_8hpp_1a4f091ce906fd8efd7042dfa7f87145f3"></a>

### `image_request`

```cpp
using atlas::renderer_content::image_request = content_request<std::shared_ptr<const image_data>>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f851d3ff3b46e6619001b4cf0945ef368be1c99c/libs/renderer_content/include/atlas/renderer_content/loader.hpp#L80)

Decoded image result.

<a name="loader_8hpp_1a1e90c4ecb5d8d175e97792360c4aab25"></a>

### `shader_request`

```cpp
using atlas::renderer_content::shader_request = content_request<std::string>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f851d3ff3b46e6619001b4cf0945ef368be1c99c/libs/renderer_content/include/atlas/renderer_content/loader.hpp#L81)

Bounded in-memory HLSL source result.

## Func

<a name="images_8hpp_1a4d3ae889a8e30a80afa7ed3c59a8d7fb"></a>

### `make_image_decoder`

```cpp
std::shared_ptr< const image_decoder > atlas::renderer_content::make_image_decoder()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f851d3ff3b46e6619001b4cf0945ef368be1c99c/libs/renderer_content/include/atlas/renderer_content/images.hpp#L60)

Select the native buffer-only decoder; SDK-free builds report unavailability.

