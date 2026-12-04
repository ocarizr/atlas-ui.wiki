# atlas::editor_flow::preview_screen

[Library index](library-editor_flow)

[Source](https://github.com/ocarizr/atlas-ui/blob/d1d199c609108bded2cb309ae98bcd42dc7276f5/libs/editor_flow/include/atlas/editor_flow/preview.hpp#L16)

Owned diagnostics do not expose runtime pointers across an editor frame.

## Public Attrib

<a name="structatlas_1_1editor__flow_1_1preview__screen_1a111abf997b5e146f6bd718b499aeaf75"></a>

### `region`

```cpp
std::string atlas::editor_flow::preview_screen::region
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d1d199c609108bded2cb309ae98bcd42dc7276f5/libs/editor_flow/include/atlas/editor_flow/preview.hpp#L18)

Active region identity.

<a name="structatlas_1_1editor__flow_1_1preview__screen_1a480ea85fb7aedfb46fef60a273131592"></a>

### `screen`

```cpp
std::string atlas::editor_flow::preview_screen::screen
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d1d199c609108bded2cb309ae98bcd42dc7276f5/libs/editor_flow/include/atlas/editor_flow/preview.hpp#L19)

Active graph instance.

<a name="structatlas_1_1editor__flow_1_1preview__screen_1adb9681b41d61903c900c44b18ef797e8"></a>

### `focus`

```cpp
std::string atlas::editor_flow::preview_screen::focus
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d1d199c609108bded2cb309ae98bcd42dc7276f5/libs/editor_flow/include/atlas/editor_flow/preview.hpp#L20)

Current authored focus, empty when another layer owns keyboard input.

<a name="structatlas_1_1editor__flow_1_1preview__screen_1a5014648532a6c617c568e07799d97bdb"></a>

### `input`

```cpp
bool atlas::editor_flow::preview_screen::input = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d1d199c609108bded2cb309ae98bcd42dc7276f5/libs/editor_flow/include/atlas/editor_flow/preview.hpp#L21)

Pointer/navigation eligibility, not simultaneous keyboard focus.

<a name="structatlas_1_1editor__flow_1_1preview__screen_1a232fcf2e692c7e54db39abf77771413c"></a>

### `popup`

```cpp
bool atlas::editor_flow::preview_screen::popup = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d1d199c609108bded2cb309ae98bcd42dc7276f5/libs/editor_flow/include/atlas/editor_flow/preview.hpp#L22)

Explicit or legacy overlay presentation.

