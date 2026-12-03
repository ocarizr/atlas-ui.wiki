# atlas::ui_images

[Library index](library-ui_images)

[Source](https://github.com/ocarizr/atlas-ui/blob/55199d0e8ac2eb9d03d0d6c255abffa9973ec81c/libs/ui_images/include/atlas/ui_images/image_cache.hpp#L9)



- [atlas::ui_images::frame_payload](api-ui_images-classatlas_1_1ui__images_1_1frame__payload)

- [atlas::ui_images::image_cache](api-ui_images-classatlas_1_1ui__images_1_1image__cache)

- [atlas::ui_images::image_cache_limits](api-ui_images-structatlas_1_1ui__images_1_1image__cache__limits)

- [atlas::ui_images::image_cache_statistics](api-ui_images-structatlas_1_1ui__images_1_1image__cache__statistics)

- [atlas::ui_images::image_entry](api-ui_images-structatlas_1_1ui__images_1_1image__entry)

- [atlas::ui_images::image_frame](api-ui_images-classatlas_1_1ui__images_1_1image__frame)

- [atlas::ui_images::image_renderer](api-ui_images-classatlas_1_1ui__images_1_1image__renderer)

- [atlas::ui_images::residency_limits](api-ui_images-structatlas_1_1ui__images_1_1residency__limits)

- [atlas::ui_images::residency_statistics](api-ui_images-structatlas_1_1ui__images_1_1residency__statistics)

## Enum

<a name="image__cache_8hpp_1ad79c2f1a201d8a5920d59861f14a2b53"></a>

### `image_status`

```cpp
image_status
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55199d0e8ac2eb9d03d0d6c255abffa9973ec81c/libs/ui_images/include/atlas/ui_images/image_cache.hpp#L12)

CPU acquisition state, separate from GPU readiness.

<a name="image__cache_8hpp_1ad79c2f1a201d8a5920d59861f14a2b53a7c6c2e5d48ab37a007cbf70d3ea25fa4"></a>

#### `pending`

Storage or ready-job decode has not completed.

<a name="image__cache_8hpp_1ad79c2f1a201d8a5920d59861f14a2b53aad05458423e19c1ff1f3c0237f8cfbed"></a>

#### `decoded`

Valid immutable pixels and intrinsic dimensions are available.

<a name="image__cache_8hpp_1ad79c2f1a201d8a5920d59861f14a2b53a26934eb377001f66e37289a5c93fe284"></a>

#### `failed`

Original acquisition/decode exception is retained.

<a name="image__cache_8hpp_1ad79c2f1a201d8a5920d59861f14a2b53a38881e0a24039dc2621e1d6f86cb71f7"></a>

#### `cancelled`

Explicit cancellation suppresses publication, even after decode completion.

## Func

<a name="image__cache_8hpp_1a862fcce9d1b9ae5ada923762d26eb21f"></a>

### `intrinsic_size`

```cpp
ui::layout_extent atlas::ui_images::intrinsic_size(const image_entry &image, ui::layout_extent placeholder={32, 32})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55199d0e8ac2eb9d03d0d6c255abffa9973ec81c/libs/ui_images/include/atlas/ui_images/image_cache.hpp#L84)

Resolve decoded dimensions or an explicit placeholder size.

Use decoded dimensions or an explicit finite nonnegative placeholder size.

