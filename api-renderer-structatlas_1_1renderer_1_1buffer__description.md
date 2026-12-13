# atlas::renderer::buffer_description

[Library index](library-renderer)

[Source](https://github.com/ocarizr/atlas-ui/blob/f39a702508a6bac18fd36c3edc89a5a91ff18337/libs/renderer/include/atlas/renderer/resources.hpp#L69)

Byte-addressed default-heap GPU buffer, fully initialized by one exact upload.

## Public Attrib

<a name="structatlas_1_1renderer_1_1buffer__description_1a220bf45fd15fe335f4d0309cb8356ba4"></a>

### `size`

```cpp
std::size_t atlas::renderer::buffer_description::size = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f39a702508a6bac18fd36c3edc89a5a91ff18337/libs/renderer/include/atlas/renderer/resources.hpp#L71)

Requested byte count, excluding native allocation alignment.

## Public Func

<a name="structatlas_1_1renderer_1_1buffer__description_1a675ef58c34d19e77617a5feaacd3b624"></a>

### `validate`

```cpp
void atlas::renderer::buffer_description::validate() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f39a702508a6bac18fd36c3edc89a5a91ff18337/libs/renderer/include/atlas/renderer/resources.hpp#L72)

Reject empty resources.

