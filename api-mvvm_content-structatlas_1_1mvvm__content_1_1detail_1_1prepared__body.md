# atlas::mvvm_content::detail::prepared_body

[Library index](library-mvvm_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/mvvm_content/include/atlas/mvvm_content/detail/prepared_binary.hpp#L23)

An intact borrowed body with its verified encoding revision.

## Public Attrib

<a name="structatlas_1_1mvvm__content_1_1detail_1_1prepared__body_1a92eb0408b277b19d2903d1324d25fcf0"></a>

### `bytes`

```cpp
std::span<const std::byte> atlas::mvvm_content::detail::prepared_body::bytes
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/mvvm_content/include/atlas/mvvm_content/detail/prepared_binary.hpp#L25)

Suffix of the original envelope.

<a name="structatlas_1_1mvvm__content_1_1detail_1_1prepared__body_1aa3d72b9cebab53aec98d0cd8a3b53aa8"></a>

### `version`

```cpp
std::uint16_t atlas::mvvm_content::detail::prepared_body::version
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/mvvm_content/include/atlas/mvvm_content/detail/prepared_binary.hpp#L26)

Confirmed supported wire version.

