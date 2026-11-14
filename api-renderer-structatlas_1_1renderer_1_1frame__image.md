# atlas::renderer::frame_image

[Library index](library-renderer)

[Source](https://github.com/ocarizr/atlas-ui/blob/9d1df00a2960dd64e57c4bbf74933ecb7db0883e/libs/renderer/include/atlas/renderer/renderer.hpp#L134)

Diagnostic readback, with tightly packed RGBA8 rows from top to bottom.

## Public Attrib

<a name="structatlas_1_1renderer_1_1frame__image_1a3374f1652dc4a646ad8f833df0e24a50"></a>

### `extent`

```cpp
surface_extent atlas::renderer::frame_image::extent
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9d1df00a2960dd64e57c4bbf74933ecb7db0883e/libs/renderer/include/atlas/renderer/renderer.hpp#L136)

Image extent.

<a name="structatlas_1_1renderer_1_1frame__image_1a8ba2343b6cf0747a1451f1fd6d639409"></a>

### `rgba`

```cpp
std::vector<std::uint8_t> atlas::renderer::frame_image::rgba
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9d1df00a2960dd64e57c4bbf74933ecb7db0883e/libs/renderer/include/atlas/renderer/renderer.hpp#L137)

Owned CPU bytes, copied after GPU completion.

