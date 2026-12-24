# atlas::mvvm_content::prepared_error

[Library index](library-mvvm_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/mvvm_content/include/atlas/mvvm_content/prepared.hpp#L30)

First wire failure with its absolute position and applicable bound.

## Public Attrib

<a name="structatlas_1_1mvvm__content_1_1prepared__error_1a62a1cb5ee2b91c77ff071050bea08b40"></a>

### `code`

```cpp
prepared_errc atlas::mvvm_content::prepared_error::code
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/mvvm_content/include/atlas/mvvm_content/prepared.hpp#L32)

Structural cause.

<a name="structatlas_1_1mvvm__content_1_1prepared__error_1a7a179673f8a659022c463a9393d69ec6"></a>

### `offset`

```cpp
std::size_t atlas::mvvm_content::prepared_error::offset
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/mvvm_content/include/atlas/mvvm_content/prepared.hpp#L33)

Zero-based byte in the complete envelope.

<a name="structatlas_1_1mvvm__content_1_1prepared__error_1a262266b7280c2d7e9138ef91ee15fa23"></a>

### `limit`

```cpp
std::size_t atlas::mvvm_content::prepared_error::limit
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/mvvm_content/include/atlas/mvvm_content/prepared.hpp#L34)

Available bytes or allowed field maximum.

