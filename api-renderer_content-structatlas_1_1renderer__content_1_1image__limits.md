# atlas::renderer_content::image_limits

[Library index](library-renderer_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/renderer_content/include/atlas/renderer_content/images.hpp#L23)

Per-image limits checked before allocating decoded pixels.

## Public Attrib

<a name="structatlas_1_1renderer__content_1_1image__limits_1aa7820a41f59abee527c10a3e2507ebfd"></a>

### `max_dimension`

```cpp
std::uint32_t atlas::renderer_content::image_limits::max_dimension = 16384
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/renderer_content/include/atlas/renderer_content/images.hpp#L25)

Maximum supported width or height.

<a name="structatlas_1_1renderer__content_1_1image__limits_1af9147a48103433b3bfb652a4767a3f4c"></a>

### `max_decoded_bytes`

```cpp
std::size_t atlas::renderer_content::image_limits::max_decoded_bytes = std::size_t{64} * 1024 * 1024
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/renderer_content/include/atlas/renderer_content/images.hpp#L26)

RGBA8 output ceiling.

## Public Func

<a name="structatlas_1_1renderer__content_1_1image__limits_1a1094c5e60999e5118e80e29f1c2ec26e"></a>

### `try_validate`

```cpp
image_result atlas::renderer_content::image_limits::try_validate() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/renderer_content/include/atlas/renderer_content/images.hpp#L27)

Check budgets before decoding.

<a name="structatlas_1_1renderer__content_1_1image__limits_1a44a3c4b1288929388e922bffcff55cba"></a>

### `validate`

```cpp
void atlas::renderer_content::image_limits::validate() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/renderer_content/include/atlas/renderer_content/images.hpp#L28)

Reject zero or unsupported limits.

