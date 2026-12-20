# atlas::ui::drag_payload

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/ui/include/atlas/ui/drag_drop.hpp#L39)

Shared immutable payload; caller buffers are copied once, not borrowed by a gesture.

## Public Func

<a name="classatlas_1_1ui_1_1drag__payload_1af7bbf3a3b04a80a276e4af9013ce7483"></a>

### `drag_payload`

```cpp
atlas::ui::drag_payload::drag_payload()=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/ui/include/atlas/ui/drag_drop.hpp#L42)

No offered data.

<a name="classatlas_1_1ui_1_1drag__payload_1a48ada0128de2def24e8075023c563d6f"></a>

### `operator bool`

```cpp
atlas::ui::drag_payload::operator bool() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/ui/include/atlas/ui/drag_drop.hpp#L49)

Whether a typed payload exists.

<a name="classatlas_1_1ui_1_1drag__payload_1a431053ca56dbbc22803b3f90eee3f365"></a>

### `type`

```cpp
std::string_view atlas::ui::drag_payload::type() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/ui/include/atlas/ui/drag_drop.hpp#L50)

Stable type key, not a path or registry pointer.

<a name="classatlas_1_1ui_1_1drag__payload_1aa071855cd446af04fc067cb246d651e2"></a>

### `bytes`

```cpp
std::span< const std::byte > atlas::ui::drag_payload::bytes() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/ui/include/atlas/ui/drag_drop.hpp#L51)

Owned values while this handle survives.

<a name="classatlas_1_1ui_1_1drag__payload_1ac57843dac49a3c2f7eb0913b4231ed95"></a>

### `text`

```cpp
std::string_view atlas::ui::drag_payload::text() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/ui/include/atlas/ui/drag_drop.hpp#L52)

Empty for a binary payload.

<a name="classatlas_1_1ui_1_1drag__payload_1a2bc45753bc27d9900654a50f560e719e"></a>

### `is_text`

```cpp
bool atlas::ui::drag_payload::is_text() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/ui/include/atlas/ui/drag_drop.hpp#L53)

Distinguish empty text from binary data.

<a name="classatlas_1_1ui_1_1drag__payload_1a0511050e025aee47097a505934cafb28"></a>

### `operator==`

```cpp
bool atlas::ui::drag_payload::operator==(const drag_payload &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/ui/include/atlas/ui/drag_drop.hpp#L54)

Compare immutable offer identity.

## Public Static Func

<a name="classatlas_1_1ui_1_1drag__payload_1abeb243662c098c50aa3387dc170bef33"></a>

### `binary`

```cpp
static drag_payload atlas::ui::drag_payload::binary(std::string_view type, std::span< const std::byte > bytes, std::shared_ptr< std::pmr::memory_resource > memory={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/ui/include/atlas/ui/drag_drop.hpp#L44)

Bounded arbitrary bytes.

<a name="classatlas_1_1ui_1_1drag__payload_1a9979b9c8202e017b07e3f3b5be1bfa16"></a>

### `text`

```cpp
static drag_payload atlas::ui::drag_payload::text(std::string_view type, std::string_view text, std::shared_ptr< std::pmr::memory_resource > memory={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/ui/include/atlas/ui/drag_drop.hpp#L47)

Bounded UTF-8 text.

