# atlas::renderer::completion_token

[Library index](library-renderer)

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/renderer/include/atlas/renderer/resources.hpp#L43)

Device-wide queue completion value; unrelated to CPU job completion.

## Public Attrib

<a name="structatlas_1_1renderer_1_1completion__token_1a383a1df2118b41fca9b4182f10123d2f"></a>

### `owner`

```cpp
std::uint64_t atlas::renderer::completion_token::owner = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/renderer/include/atlas/renderer/resources.hpp#L45)

Creating graphics-device identity.

<a name="structatlas_1_1renderer_1_1completion__token_1af5e72bf9613167059600adbf1f0a071c"></a>

### `value`

```cpp
std::uint64_t atlas::renderer::completion_token::value = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/renderer/include/atlas/renderer/resources.hpp#L46)

Monotonic direct-queue fence value.

