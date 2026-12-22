# atlas::renderer_content::image_limits

[Library index](library-renderer_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/renderer_content/include/atlas/renderer_content/images.hpp#L12)

Per-image limits checked before allocating decoded pixels.

## Public Attrib

<a name="structatlas_1_1renderer__content_1_1image__limits_1aa7820a41f59abee527c10a3e2507ebfd"></a>

### `max_dimension`

```cpp
std::uint32_t atlas::renderer_content::image_limits::max_dimension = 16384
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/renderer_content/include/atlas/renderer_content/images.hpp#L14)

Maximum supported width or height.

<a name="structatlas_1_1renderer__content_1_1image__limits_1af9147a48103433b3bfb652a4767a3f4c"></a>

### `max_decoded_bytes`

```cpp
std::size_t atlas::renderer_content::image_limits::max_decoded_bytes = std::size_t{64} * 1024 * 1024
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/renderer_content/include/atlas/renderer_content/images.hpp#L15)

RGBA8 output ceiling.

## Public Func

<a name="structatlas_1_1renderer__content_1_1image__limits_1a44a3c4b1288929388e922bffcff55cba"></a>

### `validate`

```cpp
void atlas::renderer_content::image_limits::validate() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/renderer_content/include/atlas/renderer_content/images.hpp#L16)

Reject zero or unsupported limits.

