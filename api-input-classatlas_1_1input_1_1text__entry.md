# atlas::input::text_entry

[Library index](library-input)

[Source](https://github.com/ocarizr/atlas-ui/blob/b00c40962e316e05a95eb31c4e7722f73e1edb50/libs/input/include/atlas/input/text_entry.hpp#L22)

Single-line UTF-8 draft with a scalar-aligned caret and selection.

## Public Func

<a name="classatlas_1_1input_1_1text__entry_1a136fdd3a1000f733a865886573743304"></a>

### `text_entry`

```cpp
atlas::input::text_entry::text_entry(std::size_t max_bytes=1024)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b00c40962e316e05a95eb31c4e7722f73e1edb50/libs/input/include/atlas/input/text_entry.hpp#L25)

Positive encoded-byte capacity.

<a name="classatlas_1_1input_1_1text__entry_1a0bb31534d295279d542a0faa4c012131"></a>

### `begin`

```cpp
void atlas::input::text_entry::begin(std::string_view value)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b00c40962e316e05a95eb31c4e7722f73e1edb50/libs/input/include/atlas/input/text_entry.hpp#L26)

Validate and copy atomically before starting an edit.

<a name="classatlas_1_1input_1_1text__entry_1a96877fe3deb8808a12f9c932a33e9a4e"></a>

### `append`

```cpp
bool atlas::input::text_entry::append(char32_t scalar)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b00c40962e316e05a95eb31c4e7722f73e1edb50/libs/input/include/atlas/input/text_entry.hpp#L27)

Insert at the caret or replace the current selection.

<a name="classatlas_1_1input_1_1text__entry_1af4969d6f2d09786c72c9368c1d8cbb76"></a>

### `backspace`

```cpp
void atlas::input::text_entry::backspace()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b00c40962e316e05a95eb31c4e7722f73e1edb50/libs/input/include/atlas/input/text_entry.hpp#L28)

Delete the selection or preceding scalar.

<a name="classatlas_1_1input_1_1text__entry_1afa6676007d5152d1843d162fe273fc00"></a>

### `erase`

```cpp
void atlas::input::text_entry::erase()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b00c40962e316e05a95eb31c4e7722f73e1edb50/libs/input/include/atlas/input/text_entry.hpp#L29)

Delete the selection or following scalar.

<a name="classatlas_1_1input_1_1text__entry_1a4443568b3755c6354e53cfd9b6365a67"></a>

### `move`

```cpp
void atlas::input::text_entry::move(text_motion motion, bool extend=false) noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b00c40962e316e05a95eb31c4e7722f73e1edb50/libs/input/include/atlas/input/text_entry.hpp#L30)

Move or extend selection.

<a name="classatlas_1_1input_1_1text__entry_1afa0cf48c0094fe8986b999b0b8847a2d"></a>

### `select_all`

```cpp
void atlas::input::text_entry::select_all() noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b00c40962e316e05a95eb31c4e7722f73e1edb50/libs/input/include/atlas/input/text_entry.hpp#L31)

Select the entire draft.

<a name="classatlas_1_1input_1_1text__entry_1a528b85978a5b7fd836e4984c42917ed8"></a>

### `replace_selection`

```cpp
bool atlas::input::text_entry::replace_selection(std::string_view text)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b00c40962e316e05a95eb31c4e7722f73e1edb50/libs/input/include/atlas/input/text_entry.hpp#L32)

Validate paste before modifying the draft.

<a name="classatlas_1_1input_1_1text__entry_1a3f44e2bbed33780b05b1ae2f9e4cddba"></a>

### `caret`

```cpp
std::size_t atlas::input::text_entry::caret() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b00c40962e316e05a95eb31c4e7722f73e1edb50/libs/input/include/atlas/input/text_entry.hpp#L33)

Scalar-aligned UTF-8 byte offset.

<a name="classatlas_1_1input_1_1text__entry_1a7aeaa3ed23028f1ca21089ec763e9de1"></a>

### `selection`

```cpp
std::string_view atlas::input::text_entry::selection() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b00c40962e316e05a95eb31c4e7722f73e1edb50/libs/input/include/atlas/input/text_entry.hpp#L34)

Borrow the selected UTF-8 range.

<a name="classatlas_1_1input_1_1text__entry_1aac53b121783c07439944f6b89a6201de"></a>

### `value`

```cpp
std::string_view atlas::input::text_entry::value() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b00c40962e316e05a95eb31c4e7722f73e1edb50/libs/input/include/atlas/input/text_entry.hpp#L35)

Borrow while no edit operation runs.

