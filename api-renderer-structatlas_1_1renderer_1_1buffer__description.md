# atlas::renderer::buffer_description

[Library index](library-renderer)

[Source](https://github.com/ocarizr/atlas-ui/blob/12123acc67c58773c6581490a67b41c6cd941e25/libs/renderer/include/atlas/renderer/resources.hpp#L50)

Byte-addressed default-heap GPU buffer, fully initialized by one exact upload.

## Public Attrib

<a name="structatlas_1_1renderer_1_1buffer__description_1a220bf45fd15fe335f4d0309cb8356ba4"></a>

### `size`

```cpp
std::size_t atlas::renderer::buffer_description::size = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/12123acc67c58773c6581490a67b41c6cd941e25/libs/renderer/include/atlas/renderer/resources.hpp#L52)

Requested byte count, excluding native allocation alignment.

## Public Func

<a name="structatlas_1_1renderer_1_1buffer__description_1a675ef58c34d19e77617a5feaacd3b624"></a>

### `validate`

```cpp
void atlas::renderer::buffer_description::validate() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/12123acc67c58773c6581490a67b41c6cd941e25/libs/renderer/include/atlas/renderer/resources.hpp#L53)

Reject empty resources.

