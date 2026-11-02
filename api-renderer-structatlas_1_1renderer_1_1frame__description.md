# atlas::renderer::frame_description

[Library index](library-renderer)

[Source](https://github.com/ocarizr/atlas-ui/blob/c557c09e4fdf210e19037e9b95061c7649c3242a/libs/renderer/include/atlas/renderer/renderer.hpp#L70)

Temporary foundation workload, replaced by draw packets in a later phase.

## Public Attrib

<a name="structatlas_1_1renderer_1_1frame__description_1a556b5930e4f16fbecacc37d438c9f5ea"></a>

### `clear_color`

```cpp
std::array<float, 4> atlas::renderer::frame_description::clear_color {0.04F, 0.06F, 0.1F, 1.0F}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c557c09e4fdf210e19037e9b95061c7649c3242a/libs/renderer/include/atlas/renderer/renderer.hpp#L72)

Linear RGBA clear values.

<a name="structatlas_1_1renderer_1_1frame__description_1a8faf2d8d067b3189b8ab711533a99f15"></a>

### `draw_triangle`

```cpp
bool atlas::renderer::frame_description::draw_triangle = true
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c557c09e4fdf210e19037e9b95061c7649c3242a/libs/renderer/include/atlas/renderer/renderer.hpp#L73)

Exercise a real graphics pipeline without UI dependencies.

## Public Func

<a name="structatlas_1_1renderer_1_1frame__description_1a628dbd08bd8a9e43fa52944916c39dcd"></a>

### `validate`

```cpp
void atlas::renderer::frame_description::validate() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c557c09e4fdf210e19037e9b95061c7649c3242a/libs/renderer/include/atlas/renderer/renderer.hpp#L74)

Reject nonfinite or out-of-range normalized color values.

