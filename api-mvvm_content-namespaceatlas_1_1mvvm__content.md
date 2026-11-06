# atlas::mvvm_content

[Library index](library-mvvm_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/8569668d2abee73d6dfff77995c0e15bac4d23a1/libs/mvvm_content/include/atlas/mvvm_content/document.hpp#L7)



- [atlas::mvvm_content::content_limits](api-mvvm_content-structatlas_1_1mvvm__content_1_1content__limits)

## Func

<a name="document_8hpp_1a952f069096877a2a744cd6bf0fbf7ade"></a>

### `parse_xml`

```cpp
mvvm::definition atlas::mvvm_content::parse_xml(std::string_view bytes, content_limits limits={}, const diagnostics::services &destinations={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8569668d2abee73d6dfff77995c0e15bac4d23a1/libs/mvvm_content/include/atlas/mvvm_content/document.hpp#L17)

Parse borrowed UTF-8 bytes supplied by the caller/streamer; never open a path.

<a name="document_8hpp_1a1550ad7a021036c70f111ae984ef7d31"></a>

### `write_xml`

```cpp
std::string atlas::mvvm_content::write_xml(const mvvm::definition &source, content_limits limits={}, const diagnostics::services &destinations={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8569668d2abee73d6dfff77995c0e15bac4d23a1/libs/mvvm_content/include/atlas/mvvm_content/document.hpp#L20)

Return canonical authored XML for the editor persistence boundary.

<a name="document_8hpp_1aaa8a72611b57cdff18edc189897828cb"></a>

### `generate_factory_cpp`

```cpp
std::string atlas::mvvm_content::generate_factory_cpp(const mvvm::definition &source, std::string_view function_name, content_limits limits={}, const diagnostics::services &destinations={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8569668d2abee73d6dfff77995c0e15bac4d23a1/libs/mvvm_content/include/atlas/mvvm_content/document.hpp#L23)

Generate a C++20 factory in atlas::generated; function name must start with make_.

