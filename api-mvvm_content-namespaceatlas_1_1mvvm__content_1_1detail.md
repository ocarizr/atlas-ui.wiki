# atlas::mvvm_content::detail

[Library index](library-mvvm_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/71ca0098b518a51deef2ddee2c29d2a96df0ac28/libs/mvvm_content/include/atlas/mvvm_content/detail/prepared_binary.hpp#L18)



- [atlas::mvvm_content::detail::binary](api-mvvm_content-classatlas_1_1mvvm__content_1_1detail_1_1binary)

## Typedef

<a name="prepared__envelope_8hpp_1a14b7eaa155ea34138396dbc32bada735"></a>

### `signature`

```cpp
using atlas::mvvm_content::detail::signature = std::array<std::byte, 4>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/71ca0098b518a51deef2ddee2c29d2a96df0ac28/libs/mvvm_content/include/atlas/mvvm_content/detail/prepared_envelope.hpp#L10)

Standalone prepared document kind.

## Var

<a name="prepared__binary_8hpp_1aab5c7cabda981a689a7e0ac3945fea47"></a>

### `max_prepared_bytes`

```cpp
std::size_t atlas::mvvm_content::detail::max_prepared_bytes = std::size_t{16} * 1024 * 1024
```

[Source](https://github.com/ocarizr/atlas-ui/blob/71ca0098b518a51deef2ddee2c29d2a96df0ac28/libs/mvvm_content/include/atlas/mvvm_content/detail/prepared_binary.hpp#L21)

Upper bound for a prepared content payload.

<a name="prepared__definition_8hpp_1a193ba3c17746cf8833ee38e18292a4dd"></a>

### `prepared_schema_limits`

```cpp
mvvm::schema_limits atlas::mvvm_content::detail::prepared_schema_limits {4096, 1024, 32, 65536}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/71ca0098b518a51deef2ddee2c29d2a96df0ac28/libs/mvvm_content/include/atlas/mvvm_content/detail/prepared_definition.hpp#L12)

Freeze collection bounds for this version of the wire definition.

<a name="prepared__definition_8hpp_1abebe9e51e11a8cb244794fe7d910aefa"></a>

### `prepared_scalar`

```cpp
auto atlas::mvvm_content::detail::prepared_scalar = [](auto& format, mvvm::value& value)
{
    auto tag = mvvm::type_of(value);
    format.choice(tag, mvvm::value_type::text);
    if constexpr (std::remove_reference_t<decltype(format)>::reading)
    {
        switch (tag)
        {
            case mvvm::value_type::boolean:
                value = false;
                break;
            case mvvm::value_type::integer:
                value = std::int64_t{};
                break;
            case mvvm::value_type::number:
                value = double{};
                break;
            case mvvm::value_type::text:
                value = std::string{};
                break;
        }
    }

    std::visit(
        [&](auto& field)
        {
            format.field(field);
        },
        value);
}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/71ca0098b518a51deef2ddee2c29d2a96df0ac28/libs/mvvm_content/include/atlas/mvvm_content/detail/prepared_definition.hpp#L15)

Preserve the exact ViewModel scalar type and value in the prepared format.

<a name="prepared__envelope_8hpp_1a7335966726dadfa4707a21527d27b341"></a>

### `prepared_header_size`

```cpp
std::size_t atlas::mvvm_content::detail::prepared_header_size = 14
```

[Source](https://github.com/ocarizr/atlas-ui/blob/71ca0098b518a51deef2ddee2c29d2a96df0ac28/libs/mvvm_content/include/atlas/mvvm_content/detail/prepared_envelope.hpp#L11)

Signature, version, size, checksum.

## Func

<a name="prepared__definition_8hpp_1aca4c65be607d51a04a8673a587eeddc2"></a>

### `prepared_definition`

```cpp
template <class Archive>
void atlas::mvvm_content::detail::prepared_definition(Archive &format, mvvm::definition &source, bool collections=false)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/71ca0098b518a51deef2ddee2c29d2a96df0ac28/libs/mvvm_content/include/atlas/mvvm_content/detail/prepared_definition.hpp#L48)

Preserve schema order and typed action/event protocols without native handles.

<a name="prepared__envelope_8hpp_1a4b007b970f21bfc42c7890a4a2d1beb4"></a>

### `prepared_checksum`

```cpp
std::uint32_t atlas::mvvm_content::detail::prepared_checksum(std::span< const std::byte > bytes)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/71ca0098b518a51deef2ddee2c29d2a96df0ac28/libs/mvvm_content/include/atlas/mvvm_content/detail/prepared_envelope.hpp#L14)

Detect accidental payload corruption before admitting decoded records.

<a name="prepared__envelope_8hpp_1a0732062223bb63340d07f4c67b512d5c"></a>

### `seal_prepared`

```cpp
std::vector< std::byte > atlas::mvvm_content::detail::seal_prepared(binary< false > &payload, signature magic, std::uint16_t version)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/71ca0098b518a51deef2ddee2c29d2a96df0ac28/libs/mvvm_content/include/atlas/mvvm_content/detail/prepared_envelope.hpp#L26)

Wrap one bounded typed payload in its kind and wire version.

<a name="prepared__envelope_8hpp_1aca6efb4d453099f7a8204652b876788f"></a>

### `open_prepared`

```cpp
std::span< const std::byte > atlas::mvvm_content::detail::open_prepared(std::span< const std::byte > bytes, signature magic, std::uint16_t version)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/71ca0098b518a51deef2ddee2c29d2a96df0ac28/libs/mvvm_content/include/atlas/mvvm_content/detail/prepared_envelope.hpp#L44)

Require a complete matching, intact envelope before interpreting its byte payload.

