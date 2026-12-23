# atlas::mvvm_content::detail

[Library index](library-mvvm_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/mvvm_content/include/atlas/mvvm_content/detail/prepared_binary.hpp#L17)



- [atlas::mvvm_content::detail::prepared_body](api-mvvm_content-structatlas_1_1mvvm__content_1_1detail_1_1prepared__body)

- [atlas::mvvm_content::detail::binary](api-mvvm_content-classatlas_1_1mvvm__content_1_1detail_1_1binary)

## Typedef

<a name="prepared__binary_8hpp_1a2efa62de3ee6959ae33694fc86cc6bd0"></a>

### `prepared_payload`

```cpp
using atlas::mvvm_content::detail::prepared_payload = result<prepared_body, prepared_error>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/mvvm_content/include/atlas/mvvm_content/detail/prepared_binary.hpp#L29)

Verified envelope or failure.

<a name="prepared__envelope_8hpp_1a14b7eaa155ea34138396dbc32bada735"></a>

### `signature`

```cpp
using atlas::mvvm_content::detail::signature = std::array<std::byte, 4>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/mvvm_content/include/atlas/mvvm_content/detail/prepared_envelope.hpp#L11)

Standalone prepared document kind.

<a name="prepared__envelope_8hpp_1a3d50b76b5e98dac5596c80bd80628e2d"></a>

### `prepared_bytes`

```cpp
using atlas::mvvm_content::detail::prepared_bytes = result<std::vector<std::byte>, prepared_error>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/mvvm_content/include/atlas/mvvm_content/detail/prepared_envelope.hpp#L25)

Complete wire envelope.

## Var

<a name="prepared__binary_8hpp_1aab5c7cabda981a689a7e0ac3945fea47"></a>

### `max_prepared_bytes`

```cpp
std::size_t atlas::mvvm_content::detail::max_prepared_bytes = std::size_t{16} * 1024 * 1024
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/mvvm_content/include/atlas/mvvm_content/detail/prepared_binary.hpp#L20)

Upper bound for a prepared content payload.

<a name="prepared__binary_8hpp_1a7335966726dadfa4707a21527d27b341"></a>

### `prepared_header_size`

```cpp
std::size_t atlas::mvvm_content::detail::prepared_header_size = 14
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/mvvm_content/include/atlas/mvvm_content/detail/prepared_binary.hpp#L30)

Signature, version, size, checksum.

<a name="prepared__definition_8hpp_1a193ba3c17746cf8833ee38e18292a4dd"></a>

### `prepared_schema_limits`

```cpp
mvvm::schema_limits atlas::mvvm_content::detail::prepared_schema_limits {4096, 1024, 32, 65536}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/mvvm_content/include/atlas/mvvm_content/detail/prepared_definition.hpp#L12)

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

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/mvvm_content/include/atlas/mvvm_content/detail/prepared_definition.hpp#L15)

Preserve the exact ViewModel scalar type and value in the prepared format.

## Func

<a name="prepared__definition_8hpp_1aca4c65be607d51a04a8673a587eeddc2"></a>

### `prepared_definition`

```cpp
template <class Archive>
void atlas::mvvm_content::detail::prepared_definition(Archive &format, mvvm::definition &source, bool collections=false)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/mvvm_content/include/atlas/mvvm_content/detail/prepared_definition.hpp#L48)

Preserve schema order and typed action/event protocols without native handles.

<a name="prepared__envelope_8hpp_1a9dc406e3c55bec332a0f8069c3f25065"></a>

### `prepared_checksum`

```cpp
std::uint32_t atlas::mvvm_content::detail::prepared_checksum(std::span< const std::byte > bytes) noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/mvvm_content/include/atlas/mvvm_content/detail/prepared_envelope.hpp#L14)

Detect accidental payload corruption before admitting decoded records.

<a name="prepared__envelope_8hpp_1ac188e6796ce5e2a094f894431cecc96f"></a>

### `try_seal_prepared`

```cpp
prepared_bytes atlas::mvvm_content::detail::try_seal_prepared(binary< false > &payload, signature magic, std::uint16_t version)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/mvvm_content/include/atlas/mvvm_content/detail/prepared_envelope.hpp#L28)

Refuse to publish an incomplete archive or one exceeding the total byte budget.

<a name="prepared__envelope_8hpp_1a0732062223bb63340d07f4c67b512d5c"></a>

### `seal_prepared`

```cpp
std::vector< std::byte > atlas::mvvm_content::detail::seal_prepared(binary< false > &payload, signature magic, std::uint16_t version)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/mvvm_content/include/atlas/mvvm_content/detail/prepared_envelope.hpp#L31)

Preserve the vector-returning encoder contract for established callers.

<a name="prepared__envelope_8hpp_1a7b578473412b11a7667b90565653ccd2"></a>

### `open_prepared`

```cpp
prepared_payload atlas::mvvm_content::detail::open_prepared(std::span< const std::byte > bytes, signature magic, std::uint16_t version, std::uint16_t latest=0) noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/mvvm_content/include/atlas/mvvm_content/detail/prepared_envelope.hpp#L44)

Require a complete matching, intact envelope before interpreting its byte payload.

