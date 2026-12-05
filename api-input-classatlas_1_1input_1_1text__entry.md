# atlas::input::text_entry

[Library index](library-input)

[Source](https://github.com/ocarizr/atlas-ui/blob/2a63e3965b84dbcd2c850a4f90120e6f6d9abbb3/libs/input/include/atlas/input/text_entry.hpp#L13)

Single-line UTF-8 edit buffer; commit/cancel and caret policy belong to its consumer.

## Public Func

<a name="classatlas_1_1input_1_1text__entry_1a136fdd3a1000f733a865886573743304"></a>

### `text_entry`

```cpp
atlas::input::text_entry::text_entry(std::size_t max_bytes=1024)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2a63e3965b84dbcd2c850a4f90120e6f6d9abbb3/libs/input/include/atlas/input/text_entry.hpp#L16)

Positive encoded-byte capacity.

<a name="classatlas_1_1input_1_1text__entry_1a0bb31534d295279d542a0faa4c012131"></a>

### `begin`

```cpp
void atlas::input::text_entry::begin(std::string_view value)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2a63e3965b84dbcd2c850a4f90120e6f6d9abbb3/libs/input/include/atlas/input/text_entry.hpp#L17)

Validate and copy atomically before starting an edit.

<a name="classatlas_1_1input_1_1text__entry_1a96877fe3deb8808a12f9c932a33e9a4e"></a>

### `append`

```cpp
bool atlas::input::text_entry::append(char32_t scalar)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2a63e3965b84dbcd2c850a4f90120e6f6d9abbb3/libs/input/include/atlas/input/text_entry.hpp#L18)

Reject controls, invalid Unicode and overflow unchanged.

<a name="classatlas_1_1input_1_1text__entry_1af4969d6f2d09786c72c9368c1d8cbb76"></a>

### `backspace`

```cpp
void atlas::input::text_entry::backspace()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2a63e3965b84dbcd2c850a4f90120e6f6d9abbb3/libs/input/include/atlas/input/text_entry.hpp#L19)

Remove one whole scalar; an empty edit is unchanged.

<a name="classatlas_1_1input_1_1text__entry_1aac53b121783c07439944f6b89a6201de"></a>

### `value`

```cpp
std::string_view atlas::input::text_entry::value() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2a63e3965b84dbcd2c850a4f90120e6f6d9abbb3/libs/input/include/atlas/input/text_entry.hpp#L20)

Borrow while no edit operation runs.

