# atlas::mvvm_content::detail::binary

[Library index](library-mvvm_content)

```cpp
template <bool Reading>
class atlas::mvvm_content::detail::binary
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a2a5fd84747ff6a57d8fceab930b086d27da5fd5/libs/mvvm_content/include/atlas/mvvm_content/detail/prepared_binary.hpp#L24)

Move bounded chunks into or out of an owned, endian-explicit payload.

## Public Static Attrib

<a name="classatlas_1_1mvvm__content_1_1detail_1_1binary_1afc4c3f09e73930d7b9735a4a69a51f4c"></a>

### `reading`

```cpp
bool atlas::mvvm_content::detail::binary< Reading >::reading = Reading
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a2a5fd84747ff6a57d8fceab930b086d27da5fd5/libs/mvvm_content/include/atlas/mvvm_content/detail/prepared_binary.hpp#L27)

Compile-time codec direction.

## Public Attrib

<a name="classatlas_1_1mvvm__content_1_1detail_1_1binary_1a74dab6ed8147e31600ee9c162d974f6c"></a>

### `output`

```cpp
std::vector<std::byte> atlas::mvvm_content::detail::binary< Reading >::output
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a2a5fd84747ff6a57d8fceab930b086d27da5fd5/libs/mvvm_content/include/atlas/mvvm_content/detail/prepared_binary.hpp#L162)

Owned encoded bytes.

## Public Func

<a name="classatlas_1_1mvvm__content_1_1detail_1_1binary_1a97830bebc16756d2bf965b64171b9514"></a>

### `binary`

```cpp
atlas::mvvm_content::detail::binary< Reading >::binary(std::span< const std::byte > bytes={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a2a5fd84747ff6a57d8fceab930b086d27da5fd5/libs/mvvm_content/include/atlas/mvvm_content/detail/prepared_binary.hpp#L29)

Borrow input on decode; start empty on encode.

<a name="classatlas_1_1mvvm__content_1_1detail_1_1binary_1a31299b958a4f0048c0513fef69ebc402"></a>

### `raw`

```cpp
void atlas::mvvm_content::detail::binary< Reading >::raw(std::span< std::byte > bytes)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a2a5fd84747ff6a57d8fceab930b086d27da5fd5/libs/mvvm_content/include/atlas/mvvm_content/detail/prepared_binary.hpp#L34)

Keep the entire payload within the v1 byte budget.

<a name="classatlas_1_1mvvm__content_1_1detail_1_1binary_1a2cfda607327f3c5199b9dff92b60e635"></a>

### `field`

```cpp
template <class T>
void atlas::mvvm_content::detail::binary< Reading >::field(T &value)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a2a5fd84747ff6a57d8fceab930b086d27da5fd5/libs/mvvm_content/include/atlas/mvvm_content/detail/prepared_binary.hpp#L58)

Encode supported scalars without persisting native object layout.

<a name="classatlas_1_1mvvm__content_1_1detail_1_1binary_1a81d30bf319e015aa90841192e730919c"></a>

### `fields`

```cpp
template <class... T>
void atlas::mvvm_content::detail::binary< Reading >::fields(T &... values)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a2a5fd84747ff6a57d8fceab930b086d27da5fd5/libs/mvvm_content/include/atlas/mvvm_content/detail/prepared_binary.hpp#L91)

Apply consecutive scalar fields in the documented wire order.

<a name="classatlas_1_1mvvm__content_1_1detail_1_1binary_1a8a1b460011180ed5945caaf465e429ce"></a>

### `field`

```cpp
void atlas::mvvm_content::detail::binary< Reading >::field(std::string &text)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a2a5fd84747ff6a57d8fceab930b086d27da5fd5/libs/mvvm_content/include/atlas/mvvm_content/detail/prepared_binary.hpp#L97)

Encode bounded UTF-8 text using a 32-bit byte count.

<a name="classatlas_1_1mvvm__content_1_1detail_1_1binary_1a73ccfbd08c723f7eeaa4285f8b42f403"></a>

### `choice`

```cpp
template <class T>
void atlas::mvvm_content::detail::binary< Reading >::choice(T &value, T last)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a2a5fd84747ff6a57d8fceab930b086d27da5fd5/libs/mvvm_content/include/atlas/mvvm_content/detail/prepared_binary.hpp#L110)

Restrict byte-sized wire enums before casting into the authored vocabulary.

<a name="classatlas_1_1mvvm__content_1_1detail_1_1binary_1aa95c2c2d5b026d882581fcc50a1f4e53"></a>

### `sequence`

```cpp
template <class T, class Codec>
void atlas::mvvm_content::detail::binary< Reading >::sequence(std::vector< T > &items, std::size_t maximum, Codec codec)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a2a5fd84747ff6a57d8fceab930b086d27da5fd5/libs/mvvm_content/include/atlas/mvvm_content/detail/prepared_binary.hpp#L124)

Encode ordered bounded records, checking their count before allocation.

<a name="classatlas_1_1mvvm__content_1_1detail_1_1binary_1a4fa14b9a2db913d4b96e6c2dadeb14ba"></a>

### `optional`

```cpp
template <class T, class Codec>
void atlas::mvvm_content::detail::binary< Reading >::optional(std::optional< T > &item, Codec codec)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a2a5fd84747ff6a57d8fceab930b086d27da5fd5/libs/mvvm_content/include/atlas/mvvm_content/detail/prepared_binary.hpp#L139)

Preserve the distinction between an absent record and explicit default values.

<a name="classatlas_1_1mvvm__content_1_1detail_1_1binary_1ae2e1308dfcdd5dbca6f941e7c96b0246"></a>

### `exhausted`

```cpp
bool atlas::mvvm_content::detail::binary< Reading >::exhausted() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a2a5fd84747ff6a57d8fceab930b086d27da5fd5/libs/mvvm_content/include/atlas/mvvm_content/detail/prepared_binary.hpp#L157)

Detect trailing data after the expected record.

