# atlas::renderer::surface_extent

[Library index](library-renderer)

[Source](https://github.com/ocarizr/atlas-ui/blob/c557c09e4fdf210e19037e9b95061c7649c3242a/libs/renderer/include/atlas/renderer/renderer.hpp#L62)

Physical pixel dimensions; either zero dimension suspends rendering.

## Public Attrib

<a name="structatlas_1_1renderer_1_1surface__extent_1a466194dafa640eefa0a6543d3a8590ff"></a>

### `width`

```cpp
std::uint32_t atlas::renderer::surface_extent::width = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c557c09e4fdf210e19037e9b95061c7649c3242a/libs/renderer/include/atlas/renderer/renderer.hpp#L64)

Pixel width.

<a name="structatlas_1_1renderer_1_1surface__extent_1aab15823fe1c43a474278f1832b163661"></a>

### `height`

```cpp
std::uint32_t atlas::renderer::surface_extent::height = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c557c09e4fdf210e19037e9b95061c7649c3242a/libs/renderer/include/atlas/renderer/renderer.hpp#L65)

Pixel height.

## Public Func

<a name="structatlas_1_1renderer_1_1surface__extent_1a77edbe5d8efbe4581dbaa42b2f9c1532"></a>

### `validate`

```cpp
void atlas::renderer::surface_extent::validate() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c557c09e4fdf210e19037e9b95061c7649c3242a/libs/renderer/include/atlas/renderer/renderer.hpp#L66)

Reject dimensions greater than 16384.

