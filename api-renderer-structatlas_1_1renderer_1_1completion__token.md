# atlas::renderer::completion_token

[Library index](library-renderer)

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/renderer/include/atlas/renderer/resources.hpp#L42)

Device-wide queue completion value; unrelated to CPU job completion.

## Public Attrib

<a name="structatlas_1_1renderer_1_1completion__token_1a383a1df2118b41fca9b4182f10123d2f"></a>

### `owner`

```cpp
std::uint64_t atlas::renderer::completion_token::owner = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/renderer/include/atlas/renderer/resources.hpp#L44)

Creating graphics-device identity.

<a name="structatlas_1_1renderer_1_1completion__token_1af5e72bf9613167059600adbf1f0a071c"></a>

### `value`

```cpp
std::uint64_t atlas::renderer::completion_token::value = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/renderer/include/atlas/renderer/resources.hpp#L45)

Monotonic direct-queue fence value.

