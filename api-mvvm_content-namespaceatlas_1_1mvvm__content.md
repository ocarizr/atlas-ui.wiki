# atlas::mvvm_content

[Library index](library-mvvm_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/mvvm_content/include/atlas/mvvm_content/detail/prepared_binary.hpp#L17)



- [atlas::mvvm_content::content_limits](api-mvvm_content-structatlas_1_1mvvm__content_1_1content__limits)

- [atlas::mvvm_content::prepared_error](api-mvvm_content-structatlas_1_1mvvm__content_1_1prepared__error)

## Enum

<a name="prepared_8hpp_1a77351295d3af0c35bae971725f75ff94"></a>

### `prepared_errc`

```cpp
prepared_errc
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/mvvm_content/include/atlas/mvvm_content/prepared.hpp#L13)

Structural errors reported before semantic schema compilation.

<a name="prepared_8hpp_1a77351295d3af0c35bae971725f75ff94aac273a9aa2a7a6e63ef477fa7f6d1980"></a>

#### `truncated`

An input field extends beyond its enclosing record.

<a name="prepared_8hpp_1a77351295d3af0c35bae971725f75ff94a6f6a096ec57df42f723a09528dfdb3f8"></a>

#### `byte_limit`

Document exceeds the total wire budget.

<a name="prepared_8hpp_1a77351295d3af0c35bae971725f75ff94aac201fd270c3b96beab24f2829780ab2"></a>

#### `signature`

Wrong prepared document kind.

<a name="prepared_8hpp_1a77351295d3af0c35bae971725f75ff94a2af72f100c356273d46284f6fd1dfc08"></a>

#### `version`

Unsupported wire revision.

<a name="prepared_8hpp_1a77351295d3af0c35bae971725f75ff94a0793046cd12db418149c2b688af9b27f"></a>

#### `extent`

Declared and available payload lengths differ.

<a name="prepared_8hpp_1a77351295d3af0c35bae971725f75ff94a226190d94b21d1b0c7b1a42d855e419d"></a>

#### `checksum`

The payload differs from the envelope checksum.

<a name="prepared_8hpp_1a77351295d3af0c35bae971725f75ff94af66d29efb5ba40362c0e5ccbdb07576b"></a>

#### `count_limit`

A string or sequence exceeds its protocol limit.

<a name="prepared_8hpp_1a77351295d3af0c35bae971725f75ff94a58d30fe7f8891b58bcdd66ec7496712c"></a>

#### `invalid_boolean`

Noncanonical boolean.

<a name="prepared_8hpp_1a77351295d3af0c35bae971725f75ff94a8372bfbdeec87a26f1af371b5a21ee12"></a>

#### `invalid_number`

Nonfinite floating point value.

<a name="prepared_8hpp_1a77351295d3af0c35bae971725f75ff94ab6e6e2649a76870bbdb667a9e593f4c2"></a>

#### `invalid_choice`

Unknown wire enumeration.

<a name="prepared_8hpp_1a77351295d3af0c35bae971725f75ff94afa5c42135790f6b719725ca5edb2f196"></a>

#### `invalid_text`

Invalid UTF-8 or XML scalar.

<a name="prepared_8hpp_1a77351295d3af0c35bae971725f75ff94ad1b15a08146dd96ed43fd5f48ca11fc8"></a>

#### `trailing`

Unconsumed bytes after the final field.

## Typedef

<a name="prepared_8hpp_1aa31c7a4fcc778b4157702bba8882fa48"></a>

### `prepared_read`

```cpp
using atlas::mvvm_content::prepared_read = result<mvvm::definition, prepared_error>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/mvvm_content/include/atlas/mvvm_content/prepared.hpp#L37)

Only complete wire records.

## Func

<a name="document_8hpp_1a952f069096877a2a744cd6bf0fbf7ade"></a>

### `parse_xml`

```cpp
mvvm::definition atlas::mvvm_content::parse_xml(std::string_view bytes, content_limits limits={}, const diagnostics::services &destinations={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/mvvm_content/include/atlas/mvvm_content/document.hpp#L17)

Parse borrowed UTF-8 bytes supplied by the caller/streamer; never open a path.

<a name="document_8hpp_1a1550ad7a021036c70f111ae984ef7d31"></a>

### `write_xml`

```cpp
std::string atlas::mvvm_content::write_xml(const mvvm::definition &source, content_limits limits={}, const diagnostics::services &destinations={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/mvvm_content/include/atlas/mvvm_content/document.hpp#L20)

Return canonical authored XML for the editor persistence boundary.

<a name="document_8hpp_1aaa8a72611b57cdff18edc189897828cb"></a>

### `generate_factory_cpp`

```cpp
std::string atlas::mvvm_content::generate_factory_cpp(const mvvm::definition &source, std::string_view function_name, content_limits limits={}, const diagnostics::services &destinations={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/mvvm_content/include/atlas/mvvm_content/document.hpp#L23)

Generate a C++20 factory in atlas::generated; function name must start with make_.

<a name="prepared_8hpp_1a81243a05782f32c9bec662f6e8563694"></a>

### `try_read_prepared`

```cpp
prepared_read atlas::mvvm_content::try_read_prepared(std::span< const std::byte > bytes)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/mvvm_content/include/atlas/mvvm_content/prepared.hpp#L40)

Read a complete definition without publishing a schema. Allocation may still fail.

<a name="prepared_8hpp_1aec6d56d9e6709ce9b22d7201db1b6f5b"></a>

### `encode_prepared`

```cpp
std::vector< std::byte > atlas::mvvm_content::encode_prepared(const mvvm::definition &source)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/mvvm_content/include/atlas/mvvm_content/prepared.hpp#L43)

Validate and write a bounded prepared ViewModel definition.

<a name="prepared_8hpp_1aa98d3087fb6a48757de21848f763053e"></a>

### `decode_prepared`

```cpp
mvvm::schema atlas::mvvm_content::decode_prepared(std::span< const std::byte > bytes)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/mvvm_content/include/atlas/mvvm_content/prepared.hpp#L45)

Decode and compile immutable ViewModel schema metadata without XML parsing.

