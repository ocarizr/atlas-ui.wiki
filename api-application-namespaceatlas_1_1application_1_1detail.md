# atlas::application::detail

[Library index](library-application)

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/application/include/atlas/application/runtime_literal.hpp#L12)



## Func

<a name="runtime__literal_8hpp_1ab27ce9fb9004e5a35946f22d31e30034"></a>

### `literal_byte`

```cpp
std::uint8_t atlas::application::detail::literal_byte(std::uint32_t &state) noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/application/include/atlas/application/runtime_literal.hpp#L15)

Produce a reversible byte stream for obfuscation, without a secret key.

<a name="runtime__literal_8hpp_1a04d99677c1ade61b77bb8bab84544c81"></a>

### `encode_literal`

```cpp
template <std::size_t size>
auto atlas::application::detail::encode_literal(const char(&text)[size], std::uint32_t seed)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/application/include/atlas/application/runtime_literal.hpp#L25)

Store only encoded bytes. The implicit trailing null is excluded.

<a name="runtime__literal_8hpp_1a52b587349aae53be60613723bd228451"></a>

### `decode_literal`

```cpp
std::string atlas::application::detail::decode_literal(std::span< const std::uint8_t > encoded, std::uint32_t seed)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/application/include/atlas/application/runtime_literal.hpp#L37)

Decode into owned text, preserving embedded nulls and UTF-8 bytes.

