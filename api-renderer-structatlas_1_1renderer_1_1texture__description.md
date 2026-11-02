# atlas::renderer::texture_description

[Library index](library-renderer)

[Source](https://github.com/ocarizr/atlas-ui/blob/12123acc67c58773c6581490a67b41c6cd941e25/libs/renderer/include/atlas/renderer/resources.hpp#L57)

Single-mip RGBA8 UNORM 2D texture; other formats follow in later phases.

## Public Attrib

<a name="structatlas_1_1renderer_1_1texture__description_1ab1b5e6f95dedfe9998668ff50567332e"></a>

### `width`

```cpp
std::uint32_t atlas::renderer::texture_description::width = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/12123acc67c58773c6581490a67b41c6cd941e25/libs/renderer/include/atlas/renderer/resources.hpp#L59)

Pixel width in [1, 16384].

<a name="structatlas_1_1renderer_1_1texture__description_1a9bfced2606bce6fc081c7f06663804a1"></a>

### `height`

```cpp
std::uint32_t atlas::renderer::texture_description::height = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/12123acc67c58773c6581490a67b41c6cd941e25/libs/renderer/include/atlas/renderer/resources.hpp#L60)

Pixel height in [1, 16384].

## Public Func

<a name="structatlas_1_1renderer_1_1texture__description_1a9f425dd07509ddaa974ad5bacd4f628f"></a>

### `validate`

```cpp
void atlas::renderer::texture_description::validate() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/12123acc67c58773c6581490a67b41c6cd941e25/libs/renderer/include/atlas/renderer/resources.hpp#L61)

Reject empty/oversized extents.

