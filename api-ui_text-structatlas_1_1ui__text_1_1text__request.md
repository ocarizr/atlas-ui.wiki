# atlas::ui_text::text_request

[Library index](library-ui_text)

[Source](https://github.com/ocarizr/atlas-ui/blob/fd31eca2f0b4cce4cbc9eb4d0567be06717c8cd3/libs/ui_text/include/atlas/ui_text/text_layout.hpp#L13)

Layout dimensions are logical DIPs; DPI affects coverage density.

## Public Attrib

<a name="structatlas_1_1ui__text_1_1text__request_1a29ebfa8442b91026012428f29dd7454f"></a>

### `text`

```cpp
std::string_view atlas::ui_text::text_request::text
```

[Source](https://github.com/ocarizr/atlas-ui/blob/fd31eca2f0b4cce4cbc9eb4d0567be06717c8cd3/libs/ui_text/include/atlas/ui_text/text_layout.hpp#L15)

UTF-8 including line breaks.

<a name="structatlas_1_1ui__text_1_1text__request_1aed5143e86aa73ca8034684244514eb9c"></a>

### `family`

```cpp
std::string_view atlas::ui_text::text_request::family = "Segoe UI"
```

[Source](https://github.com/ocarizr/atlas-ui/blob/fd31eca2f0b4cce4cbc9eb4d0567be06717c8cd3/libs/ui_text/include/atlas/ui_text/text_layout.hpp#L16)

Installed font family, with system fallback.

<a name="structatlas_1_1ui__text_1_1text__request_1ad1336982041bc80cdec46cee0bcb93af"></a>

### `locale`

```cpp
std::string_view atlas::ui_text::text_request::locale = "en-US"
```

[Source](https://github.com/ocarizr/atlas-ui/blob/fd31eca2f0b4cce4cbc9eb4d0567be06717c8cd3/libs/ui_text/include/atlas/ui_text/text_layout.hpp#L17)

DirectWrite locale name.

<a name="structatlas_1_1ui__text_1_1text__request_1ae9144f3416da8f0544dffdab0175f469"></a>

### `size`

```cpp
float atlas::ui_text::text_request::size = 16
```

[Source](https://github.com/ocarizr/atlas-ui/blob/fd31eca2f0b4cce4cbc9eb4d0567be06717c8cd3/libs/ui_text/include/atlas/ui_text/text_layout.hpp#L18)

Font size in DIPs.

<a name="structatlas_1_1ui__text_1_1text__request_1ab3bb36f106b7dcfba41cb00ae5127347"></a>

### `width`

```cpp
float atlas::ui_text::text_request::width = 4096
```

[Source](https://github.com/ocarizr/atlas-ui/blob/fd31eca2f0b4cce4cbc9eb4d0567be06717c8cd3/libs/ui_text/include/atlas/ui_text/text_layout.hpp#L19)

Layout width in DIPs.

<a name="structatlas_1_1ui__text_1_1text__request_1a3194959dcd5376102d329c86a1c0e7f7"></a>

### `dpi`

```cpp
float atlas::ui_text::text_request::dpi = 96
```

[Source](https://github.com/ocarizr/atlas-ui/blob/fd31eca2f0b4cce4cbc9eb4d0567be06717c8cd3/libs/ui_text/include/atlas/ui_text/text_layout.hpp#L20)

Physical pixels per logical 96 DIPs.

<a name="structatlas_1_1ui__text_1_1text__request_1ad470179c0e2474b72a9f712647637ab7"></a>

### `wrap`

```cpp
bool atlas::ui_text::text_request::wrap = true
```

[Source](https://github.com/ocarizr/atlas-ui/blob/fd31eca2f0b4cce4cbc9eb4d0567be06717c8cd3/libs/ui_text/include/atlas/ui_text/text_layout.hpp#L21)

Wrap using native line break opportunities.

<a name="structatlas_1_1ui__text_1_1text__request_1a1e0d4e3dcddac9430decf7ad1f9b6d82"></a>

### `right_to_left`

```cpp
bool atlas::ui_text::text_request::right_to_left = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/fd31eca2f0b4cce4cbc9eb4d0567be06717c8cd3/libs/ui_text/include/atlas/ui_text/text_layout.hpp#L22)

Base paragraph direction; mixed runs are shaped natively.

<a name="structatlas_1_1ui__text_1_1text__request_1ae51ad70d4d5f8b592959631eb6b714fd"></a>

### `ellipsis`

```cpp
bool atlas::ui_text::text_request::ellipsis = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/fd31eca2f0b4cce4cbc9eb4d0567be06717c8cd3/libs/ui_text/include/atlas/ui_text/text_layout.hpp#L23)

Mark visually trimmed text at the layout's horizontal boundary.

