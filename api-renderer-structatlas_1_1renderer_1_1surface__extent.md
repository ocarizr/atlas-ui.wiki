# atlas::renderer::surface_extent

[Library index](library-renderer)

[Source](https://github.com/ocarizr/atlas-ui/blob/9b6e94ff6d7d84fd6e80e5ebb31c53e4661b88cc/libs/renderer/include/atlas/renderer/renderer.hpp#L68)

Physical pixel dimensions; either zero dimension suspends rendering.

## Public Attrib

<a name="structatlas_1_1renderer_1_1surface__extent_1a466194dafa640eefa0a6543d3a8590ff"></a>

### `width`

```cpp
std::uint32_t atlas::renderer::surface_extent::width = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9b6e94ff6d7d84fd6e80e5ebb31c53e4661b88cc/libs/renderer/include/atlas/renderer/renderer.hpp#L70)

Pixel width.

<a name="structatlas_1_1renderer_1_1surface__extent_1aab15823fe1c43a474278f1832b163661"></a>

### `height`

```cpp
std::uint32_t atlas::renderer::surface_extent::height = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9b6e94ff6d7d84fd6e80e5ebb31c53e4661b88cc/libs/renderer/include/atlas/renderer/renderer.hpp#L71)

Pixel height.

## Public Func

<a name="structatlas_1_1renderer_1_1surface__extent_1a77edbe5d8efbe4581dbaa42b2f9c1532"></a>

### `validate`

```cpp
void atlas::renderer::surface_extent::validate() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9b6e94ff6d7d84fd6e80e5ebb31c53e4661b88cc/libs/renderer/include/atlas/renderer/renderer.hpp#L72)

Reject dimensions greater than 16384.

