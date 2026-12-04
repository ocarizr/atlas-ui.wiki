# atlas::accessibility::identity

[Library index](library-accessibility)

[Source](https://github.com/ocarizr/atlas-ui/blob/d1d199c609108bded2cb309ae98bcd42dc7276f5/libs/accessibility/include/atlas/accessibility/channel.hpp#L15)

Complete opaque identity; slot reuse requires a different generation.

## Public Attrib

<a name="structatlas_1_1accessibility_1_1identity_1a3bb33d77fe0f406056df19c3bca17725"></a>

### `index`

```cpp
std::uint32_t atlas::accessibility::identity::index = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d1d199c609108bded2cb309ae98bcd42dc7276f5/libs/accessibility/include/atlas/accessibility/channel.hpp#L17)

Source-local slot.

<a name="structatlas_1_1accessibility_1_1identity_1a8f83ad80f9b54d767f284be594c53d6c"></a>

### `generation`

```cpp
std::uint32_t atlas::accessibility::identity::generation = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d1d199c609108bded2cb309ae98bcd42dc7276f5/libs/accessibility/include/atlas/accessibility/channel.hpp#L18)

Zero is invalid.

<a name="structatlas_1_1accessibility_1_1identity_1acfe2a6f9bcb92bc0b5cd8a13188da8aa"></a>

### `session`

```cpp
std::uint64_t atlas::accessibility::identity::session = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d1d199c609108bded2cb309ae98bcd42dc7276f5/libs/accessibility/include/atlas/accessibility/channel.hpp#L19)

Independent owner namespace.

## Public Func

<a name="structatlas_1_1accessibility_1_1identity_1a484e26efe76cc67e30ef67e998d67ed2"></a>

### `operator==`

```cpp
bool atlas::accessibility::identity::operator==(const identity &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d1d199c609108bded2cb309ae98bcd42dc7276f5/libs/accessibility/include/atlas/accessibility/channel.hpp#L20)

Exact identity comparison.

