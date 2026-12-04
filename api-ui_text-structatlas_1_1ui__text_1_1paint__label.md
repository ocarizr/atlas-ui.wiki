# atlas::ui_text::paint_label

[Library index](library-ui_text)

[Source](https://github.com/ocarizr/atlas-ui/blob/d1d199c609108bded2cb309ae98bcd42dc7276f5/libs/ui_text/include/atlas/ui_text/paint.hpp#L12)

Placement, color and resident texture namespace for a shaped label.

## Public Attrib

<a name="structatlas_1_1ui__text_1_1paint__label_1a0a9707d72ef79bc1fa44e7bff8ea3347"></a>

### `label`

```cpp
std::size_t atlas::ui_text::paint_label::label = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d1d199c609108bded2cb309ae98bcd42dc7276f5/libs/ui_text/include/atlas/ui_text/paint.hpp#L14)

Index in the packed atlas.

<a name="structatlas_1_1ui__text_1_1paint__label_1ab4f171fdc12eda1db352340e8925a4b2"></a>

### `origin`

```cpp
ui::layout_point atlas::ui_text::paint_label::origin
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d1d199c609108bded2cb309ae98bcd42dc7276f5/libs/ui_text/include/atlas/ui_text/paint.hpp#L15)

Logical label origin in the viewport.

<a name="structatlas_1_1ui__text_1_1paint__label_1a2aea3dec6438fad39b66415e68c61067"></a>

### `clip`

```cpp
ui::layout_rect atlas::ui_text::paint_label::clip
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d1d199c609108bded2cb309ae98bcd42dc7276f5/libs/ui_text/include/atlas/ui_text/paint.hpp#L16)

Ancestor/viewport clip.

<a name="structatlas_1_1ui__text_1_1paint__label_1ad6d0810004084411a9ac3c40b318fcd9"></a>

### `color`

```cpp
std::array<float, 4> atlas::ui_text::paint_label::color {1, 1, 1, 1}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d1d199c609108bded2cb309ae98bcd42dc7276f5/libs/ui_text/include/atlas/ui_text/paint.hpp#L17)

Linear straight-alpha tint.

<a name="structatlas_1_1ui__text_1_1paint__label_1ab08f79f248478f8655f33074c8a1bdc1"></a>

### `first_texture_key`

```cpp
std::uint64_t atlas::ui_text::paint_label::first_texture_key = 1
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d1d199c609108bded2cb309ae98bcd42dc7276f5/libs/ui_text/include/atlas/ui_text/paint.hpp#L18)

First application-reserved atlas texture key.

