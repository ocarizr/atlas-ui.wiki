# atlas::renderer::vertex

[Library index](library-renderer)

[Source](https://github.com/ocarizr/atlas-ui/blob/5088eba6ce7e46bc182766ef033cd6c0fc92f5d7/libs/renderer/include/atlas/renderer/passes.hpp#L13)

Fixed interleaved vertex ABI used by generic 2D and 3D geometry.

## Public Attrib

<a name="structatlas_1_1renderer_1_1vertex_1ac248a598ecac440a31e747a9cb449a80"></a>

### `position`

```cpp
std::array<float, 3> atlas::renderer::vertex::position {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5088eba6ce7e46bc182766ef033cd6c0fc92f5d7/libs/renderer/include/atlas/renderer/passes.hpp#L15)

Clip-space input before the draw transform.

<a name="structatlas_1_1renderer_1_1vertex_1a47813b6b665b42535817636da3f92f70"></a>

### `color`

```cpp
std::array<float, 4> atlas::renderer::vertex::color {1, 1, 1, 1}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5088eba6ce7e46bc182766ef033cd6c0fc92f5d7/libs/renderer/include/atlas/renderer/passes.hpp#L16)

Linear modulation color.

<a name="structatlas_1_1renderer_1_1vertex_1aa8cb90ea219f6ed2c61237b599c4f1dd"></a>

### `uv`

```cpp
std::array<float, 2> atlas::renderer::vertex::uv {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5088eba6ce7e46bc182766ef033cd6c0fc92f5d7/libs/renderer/include/atlas/renderer/passes.hpp#L17)

Texture coordinates.

