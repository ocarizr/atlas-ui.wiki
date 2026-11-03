# atlas::renderer::texture_description

[Library index](library-renderer)

[Source](https://github.com/ocarizr/atlas-ui/blob/1f8d38323eb599afb237f18e69b43eceb04e14d6/libs/renderer/include/atlas/renderer/resources.hpp#L67)

Single-mip 2D allocation: RGBA8 color/sample data or D32 depth data.

## Public Attrib

<a name="structatlas_1_1renderer_1_1texture__description_1ab1b5e6f95dedfe9998668ff50567332e"></a>

### `width`

```cpp
std::uint32_t atlas::renderer::texture_description::width = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/1f8d38323eb599afb237f18e69b43eceb04e14d6/libs/renderer/include/atlas/renderer/resources.hpp#L69)

Pixel width in [1, 16384].

<a name="structatlas_1_1renderer_1_1texture__description_1a9bfced2606bce6fc081c7f06663804a1"></a>

### `height`

```cpp
std::uint32_t atlas::renderer::texture_description::height = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/1f8d38323eb599afb237f18e69b43eceb04e14d6/libs/renderer/include/atlas/renderer/resources.hpp#L70)

Pixel height in [1, 16384].

<a name="structatlas_1_1renderer_1_1texture__description_1a53a13bd0542432aad692780e621b6889"></a>

### `role`

```cpp
texture_role atlas::renderer::texture_description::role = texture_role::sampled
```

[Source](https://github.com/ocarizr/atlas-ui/blob/1f8d38323eb599afb237f18e69b43eceb04e14d6/libs/renderer/include/atlas/renderer/resources.hpp#L71)

Immutable attachment capability.

## Public Func

<a name="structatlas_1_1renderer_1_1texture__description_1a9f425dd07509ddaa974ad5bacd4f628f"></a>

### `validate`

```cpp
void atlas::renderer::texture_description::validate() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/1f8d38323eb599afb237f18e69b43eceb04e14d6/libs/renderer/include/atlas/renderer/resources.hpp#L72)

Reject empty/oversized extents.

