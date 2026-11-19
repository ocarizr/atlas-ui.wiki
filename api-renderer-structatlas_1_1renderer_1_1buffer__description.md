# atlas::renderer::buffer_description

[Library index](library-renderer)

[Source](https://github.com/ocarizr/atlas-ui/blob/e86d2fec07591a74f96877ea09c988f912fe7fa1/libs/renderer/include/atlas/renderer/resources.hpp#L60)

Byte-addressed default-heap GPU buffer, fully initialized by one exact upload.

## Public Attrib

<a name="structatlas_1_1renderer_1_1buffer__description_1a220bf45fd15fe335f4d0309cb8356ba4"></a>

### `size`

```cpp
std::size_t atlas::renderer::buffer_description::size = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e86d2fec07591a74f96877ea09c988f912fe7fa1/libs/renderer/include/atlas/renderer/resources.hpp#L62)

Requested byte count, excluding native allocation alignment.

## Public Func

<a name="structatlas_1_1renderer_1_1buffer__description_1a675ef58c34d19e77617a5feaacd3b624"></a>

### `validate`

```cpp
void atlas::renderer::buffer_description::validate() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e86d2fec07591a74f96877ea09c988f912fe7fa1/libs/renderer/include/atlas/renderer/resources.hpp#L63)

Reject empty resources.

