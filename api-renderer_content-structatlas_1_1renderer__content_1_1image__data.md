# atlas::renderer_content::image_data

[Library index](library-renderer_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/renderer_content/include/atlas/renderer_content/images.hpp#L32)

Tight straight-alpha RGBA8; allocation policy stays alive until pixels are freed.

## Public Attrib

<a name="structatlas_1_1renderer__content_1_1image__data_1adaebd3e9132b4626eab1f629c3a8ea0a"></a>

### `memory`

```cpp
std::shared_ptr<std::pmr::memory_resource> atlas::renderer_content::image_data::memory
```

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/renderer_content/include/atlas/renderer_content/images.hpp#L40)

Retained thread-safe allocator.

<a name="structatlas_1_1renderer__content_1_1image__data_1ae0f1d309ae831f3f5feda9baa1981813"></a>

### `pixels`

```cpp
std::pmr::vector<std::byte> atlas::renderer_content::image_data::pixels
```

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/renderer_content/include/atlas/renderer_content/images.hpp#L41)

Top-to-bottom rows with no padding.

<a name="structatlas_1_1renderer__content_1_1image__data_1abd40773d99faa1bb7815473542a83ad4"></a>

### `width`

```cpp
std::uint32_t atlas::renderer_content::image_data::width = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/renderer_content/include/atlas/renderer_content/images.hpp#L42)

Decoded horizontal extent.

<a name="structatlas_1_1renderer__content_1_1image__data_1a50bf29ce07eb1591e4e3ac2910dc7a6e"></a>

### `height`

```cpp
std::uint32_t atlas::renderer_content::image_data::height = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/renderer_content/include/atlas/renderer_content/images.hpp#L43)

Decoded vertical extent.

## Public Func

<a name="structatlas_1_1renderer__content_1_1image__data_1a7d3d0053bb6d74fcb02d3a5d531d880d"></a>

### `image_data`

```cpp
atlas::renderer_content::image_data::image_data(std::shared_ptr< std::pmr::memory_resource > resource={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/renderer_content/include/atlas/renderer_content/images.hpp#L34)

Retain allocator before constructing pixels.

<a name="structatlas_1_1renderer__content_1_1image__data_1a112d379343806c97ade081a387c082d2"></a>

### `image_data`

```cpp
atlas::renderer_content::image_data::image_data(const image_data &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/renderer_content/include/atlas/renderer_content/images.hpp#L36)

Share immutable payload ownership instead of copying.

<a name="structatlas_1_1renderer__content_1_1image__data_1a968268237299b8549425efdd0613c4a3"></a>

### `operator=`

```cpp
image_data & atlas::renderer_content::image_data::operator=(const image_data &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/renderer_content/include/atlas/renderer_content/images.hpp#L39)

Preserve allocator/storage destruction order.

<a name="structatlas_1_1renderer__content_1_1image__data_1a439981470c143d1b365dce34f4c8ac59"></a>

### `try_validate`

```cpp
image_result atlas::renderer_content::image_data::try_validate(image_limits limits={}) const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/renderer_content/include/atlas/renderer_content/images.hpp#L44)

Check tight RGBA8.

<a name="structatlas_1_1renderer__content_1_1image__data_1a7f43b8e2a0e7ee7514696358762422ab"></a>

### `validate`

```cpp
void atlas::renderer_content::image_data::validate(image_limits limits={}) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/renderer_content/include/atlas/renderer_content/images.hpp#L45)

Require exact bounded RGBA storage.

