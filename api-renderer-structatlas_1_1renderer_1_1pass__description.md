# atlas::renderer::pass_description

[Library index](library-renderer)

[Source](https://github.com/ocarizr/atlas-ui/blob/33a2874c1aac573795139727063a7b3e19b54667/libs/renderer/include/atlas/renderer/passes.hpp#L122)

Ordered draws sharing attachment and load/store state.

## Public Attrib

<a name="structatlas_1_1renderer_1_1pass__description_1a95044b91913ea10e9ca877b7cfdc84e4"></a>

### `color`

```cpp
color_attachment atlas::renderer::pass_description::color
```

[Source](https://github.com/ocarizr/atlas-ui/blob/33a2874c1aac573795139727063a7b3e19b54667/libs/renderer/include/atlas/renderer/passes.hpp#L124)

Required color output.

<a name="structatlas_1_1renderer_1_1pass__description_1a5457fdc17a2c831f689a25c520b1e76c"></a>

### `depth`

```cpp
std::optional<depth_attachment> atlas::renderer::pass_description::depth
```

[Source](https://github.com/ocarizr/atlas-ui/blob/33a2874c1aac573795139727063a7b3e19b54667/libs/renderer/include/atlas/renderer/passes.hpp#L125)

Optional matching depth output.

<a name="structatlas_1_1renderer_1_1pass__description_1a297ef1f80dff7f37de0d039974f33e85"></a>

### `draws`

```cpp
std::vector<draw_packet> atlas::renderer::pass_description::draws
```

[Source](https://github.com/ocarizr/atlas-ui/blob/33a2874c1aac573795139727063a7b3e19b54667/libs/renderer/include/atlas/renderer/passes.hpp#L126)

Stable submission order.

