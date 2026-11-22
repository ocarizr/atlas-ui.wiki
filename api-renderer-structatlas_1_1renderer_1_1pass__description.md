# atlas::renderer::pass_description

[Library index](library-renderer)

[Source](https://github.com/ocarizr/atlas-ui/blob/c056c15da6ff429c2c5440b9b7c175d3a123aa7f/libs/renderer/include/atlas/renderer/passes.hpp#L137)

Ordered draws sharing attachment and load/store state.

## Public Attrib

<a name="structatlas_1_1renderer_1_1pass__description_1a95044b91913ea10e9ca877b7cfdc84e4"></a>

### `color`

```cpp
color_attachment atlas::renderer::pass_description::color
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c056c15da6ff429c2c5440b9b7c175d3a123aa7f/libs/renderer/include/atlas/renderer/passes.hpp#L139)

Required color output.

<a name="structatlas_1_1renderer_1_1pass__description_1a5457fdc17a2c831f689a25c520b1e76c"></a>

### `depth`

```cpp
std::optional<depth_attachment> atlas::renderer::pass_description::depth
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c056c15da6ff429c2c5440b9b7c175d3a123aa7f/libs/renderer/include/atlas/renderer/passes.hpp#L140)

Optional matching depth output.

<a name="structatlas_1_1renderer_1_1pass__description_1a297ef1f80dff7f37de0d039974f33e85"></a>

### `draws`

```cpp
std::vector<draw_packet> atlas::renderer::pass_description::draws
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c056c15da6ff429c2c5440b9b7c175d3a123aa7f/libs/renderer/include/atlas/renderer/passes.hpp#L141)

Stable submission order.

