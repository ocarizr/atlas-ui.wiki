# atlas::window::window_state

[Library index](library-window)

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/window/include/atlas/window/window.hpp#L32)

Snapshot produced by processing native window messages.

## Public Attrib

<a name="structatlas_1_1window_1_1window__state_1a842be4c82941d37d254148170a0c1441"></a>

### `width`

```cpp
std::uint32_t atlas::window::window_state::width = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/window/include/atlas/window/window.hpp#L34)

Current physical client width.

<a name="structatlas_1_1window_1_1window__state_1a0a55db46a5d3960111dbcceebd2a9fcc"></a>

### `height`

```cpp
std::uint32_t atlas::window::window_state::height = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/window/include/atlas/window/window.hpp#L35)

Current physical client height.

<a name="structatlas_1_1window_1_1window__state_1add09f004ec86445002fb7976f3f3ebee"></a>

### `dpi_scale`

```cpp
float atlas::window::window_state::dpi_scale = 1
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/window/include/atlas/window/window.hpp#L36)

Native DPI relative to 96 DPI.

<a name="structatlas_1_1window_1_1window__state_1a8742a68d42ae21c3e97647bb6da90dd9"></a>

### `minimized`

```cpp
bool atlas::window::window_state::minimized = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/window/include/atlas/window/window.hpp#L37)

Rendering should suspend while minimized.

<a name="structatlas_1_1window_1_1window__state_1af2f3326c23ab95aa7a87100428bab2f1"></a>

### `close_requested`

```cpp
bool atlas::window::window_state::close_requested = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/window/include/atlas/window/window.hpp#L38)

Application should leave its loop.

