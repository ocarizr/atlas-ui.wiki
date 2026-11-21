# atlas::renderer_content::image_decoder

[Library index](library-renderer_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/99b2ae7cddfd7bfa4d1df97eda7ec60196e2deff/libs/renderer_content/include/atlas/renderer_content/images.hpp#L36)

Reentrant decoder interface; implementations may not open storage or retain input spans.

## Public Func

<a name="classatlas_1_1renderer__content_1_1image__decoder_1a676be999583d051193dca541d7a16b82"></a>

### `~image_decoder`

```cpp
virtual atlas::renderer_content::image_decoder::~image_decoder()=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/99b2ae7cddfd7bfa4d1df97eda7ec60196e2deff/libs/renderer_content/include/atlas/renderer_content/images.hpp#L39)

Release after all accepted decodes finish.

<a name="classatlas_1_1renderer__content_1_1image__decoder_1a2313cdf3ce8c81acf249f7b7e9d7c43b"></a>

### `decode`

```cpp
virtual std::shared_ptr< const image_data > atlas::renderer_content::image_decoder::decode(std::span< const std::uint8_t > encoded, image_limits limits, std::shared_ptr< std::pmr::memory_resource > memory, std::stop_token stop) const =0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/99b2ae7cddfd7bfa4d1df97eda7ec60196e2deff/libs/renderer_content/include/atlas/renderer_content/images.hpp#L41)

Check caps before output allocation and cooperate with cancellation.

