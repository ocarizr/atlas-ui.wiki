# atlas::localization::catalog_error

[Library index](library-localization)

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/localization/include/atlas/localization/validation.hpp#L51)

Zero-based coordinates refer to the original input, never the sorted index.

## Public Static Attrib

<a name="structatlas_1_1localization_1_1catalog__error_1a046e20bfe1ffa748dbb2254190f183ae"></a>

### `absent`

```cpp
auto atlas::localization::catalog_error::absent = std::string_view::npos
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/localization/include/atlas/localization/validation.hpp#L53)

Coordinate does not apply.

## Public Attrib

<a name="structatlas_1_1localization_1_1catalog__error_1a2f48f47585176176ac47d19cf20f0f9c"></a>

### `code`

```cpp
catalog_errc atlas::localization::catalog_error::code
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/localization/include/atlas/localization/validation.hpp#L54)

Stable reason.

<a name="structatlas_1_1localization_1_1catalog__error_1a1a1c6a06986d297b91f563a02541d32d"></a>

### `operation`

```cpp
catalog_operation atlas::localization::catalog_error::operation
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/localization/include/atlas/localization/validation.hpp#L55)

Rejected validation step.

<a name="structatlas_1_1localization_1_1catalog__error_1aa102fcd6e65e021e46c13892e9cadd0b"></a>

### `language_index`

```cpp
std::size_t atlas::localization::catalog_error::language_index = absent
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/localization/include/atlas/localization/validation.hpp#L56)

Table position.

<a name="structatlas_1_1localization_1_1catalog__error_1ad51d99ae6accd4c89176099a9287d335"></a>

### `message_index`

```cpp
std::size_t atlas::localization::catalog_error::message_index = absent
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/localization/include/atlas/localization/validation.hpp#L57)

Message position within the table.

<a name="structatlas_1_1localization_1_1catalog__error_1a6d8cecfc082d7b95acc23c54a19e528e"></a>

### `form_index`

```cpp
std::size_t atlas::localization::catalog_error::form_index = absent
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/localization/include/atlas/localization/validation.hpp#L58)

Plural category position.

<a name="structatlas_1_1localization_1_1catalog__error_1a6c13a15aa1fa29c71bca8b83bc701fb5"></a>

### `byte_offset`

```cpp
std::size_t atlas::localization::catalog_error::byte_offset = absent
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/localization/include/atlas/localization/validation.hpp#L59)

Byte in the selected field, possibly one past the end.

<a name="structatlas_1_1localization_1_1catalog__error_1a86f0399deb80b444c4dd5e33930426ad"></a>

### `required_slots`

```cpp
std::size_t atlas::localization::catalog_error::required_slots = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/localization/include/atlas/localization/validation.hpp#L60)

Required capacity for insufficient_space.

