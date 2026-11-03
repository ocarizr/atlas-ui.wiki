# atlas::window::window_options

[Library index](library-window)

[Source](https://github.com/ocarizr/atlas-ui/blob/c02a746d8a62c119bb4d1b93e04ccdc02cfdfd81/libs/window/include/atlas/window/window.hpp#L21)

Initial client-area configuration; dimensions are physical pixels.

## Public Attrib

<a name="structatlas_1_1window_1_1window__options_1a6c7eba479ac7b2f80ac74de1bf9ed676"></a>

### `title`

```cpp
std::string atlas::window::window_options::title = "Atlas"
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c02a746d8a62c119bb4d1b93e04ccdc02cfdfd81/libs/window/include/atlas/window/window.hpp#L23)

UTF-8 window title.

<a name="structatlas_1_1window_1_1window__options_1a7ffeeb2b3be27405045a60e04bfff30f"></a>

### `width`

```cpp
std::uint32_t atlas::window::window_options::width = 960
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c02a746d8a62c119bb4d1b93e04ccdc02cfdfd81/libs/window/include/atlas/window/window.hpp#L24)

Initial client width.

<a name="structatlas_1_1window_1_1window__options_1afe6e7768a6a1ae9fafa017d43f1ddf46"></a>

### `height`

```cpp
std::uint32_t atlas::window::window_options::height = 540
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c02a746d8a62c119bb4d1b93e04ccdc02cfdfd81/libs/window/include/atlas/window/window.hpp#L25)

Initial client height.

<a name="structatlas_1_1window_1_1window__options_1a8d73202cac03cc440795b537ed2215ab"></a>

### `visible`

```cpp
bool atlas::window::window_options::visible = true
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c02a746d8a62c119bb4d1b93e04ccdc02cfdfd81/libs/window/include/atlas/window/window.hpp#L26)

Show the window after creation.

## Public Func

<a name="structatlas_1_1window_1_1window__options_1a99400f764dc63bb023b8785cd4870ac2"></a>

### `validate`

```cpp
void atlas::window::window_options::validate() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c02a746d8a62c119bb4d1b93e04ccdc02cfdfd81/libs/window/include/atlas/window/window.hpp#L27)

Reject invalid sizes and ambiguous titles.

