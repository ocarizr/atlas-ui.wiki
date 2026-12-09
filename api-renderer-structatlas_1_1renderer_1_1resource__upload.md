# atlas::renderer::resource_upload

[Library index](library-renderer)

[Source](https://github.com/ocarizr/atlas-ui/blob/ee8dac62663731f5b09ac0cd49bce4b715d92cea/libs/renderer/include/atlas/renderer/resources.hpp#L35)

Borrowed full payload; copied before upload returns, in caller order.

## Public Attrib

<a name="structatlas_1_1renderer_1_1resource__upload_1ab53ac9fee4a3d7025ef5b071cab50d9a"></a>

### `destination`

```cpp
std::variant<buffer_handle, texture_handle> atlas::renderer::resource_upload::destination
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ee8dac62663731f5b09ac0cd49bce4b715d92cea/libs/renderer/include/atlas/renderer/resources.hpp#L37)

Store-local target.

<a name="structatlas_1_1renderer_1_1resource__upload_1a1aac5d5a5fa63fd61f4fc8bde96dcfb7"></a>

### `bytes`

```cpp
std::span<const std::byte> atlas::renderer::resource_upload::bytes
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ee8dac62663731f5b09ac0cd49bce4b715d92cea/libs/renderer/include/atlas/renderer/resources.hpp#L38)

Exact tight payload, including all texture mips.

