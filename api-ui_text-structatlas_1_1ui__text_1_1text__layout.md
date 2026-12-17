# atlas::ui_text::text_layout

[Library index](library-ui_text)

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/ui_text/include/atlas/ui_text/text_layout.hpp#L41)

Owned value-only measurement and coverage, safe to pass between owner phases.

## Public Attrib

<a name="structatlas_1_1ui__text_1_1text__layout_1a0d216a4e4d6153c91e43a9f31c817c3d"></a>

### `size`

```cpp
ui::layout_extent atlas::ui_text::text_layout::size
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/ui_text/include/atlas/ui_text/text_layout.hpp#L43)

Logical content size including trailing whitespace.

<a name="structatlas_1_1ui__text_1_1text__layout_1aaba383c98042374c12e102dfcd7247be"></a>

### `lines`

```cpp
std::uint32_t atlas::ui_text::text_layout::lines = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/ui_text/include/atlas/ui_text/text_layout.hpp#L44)

Native line count.

<a name="structatlas_1_1ui__text_1_1text__layout_1a8052d34d3eb94c954016b5853f9e9a0e"></a>

### `faces`

```cpp
std::size_t atlas::ui_text::text_layout::faces = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/ui_text/include/atlas/ui_text/text_layout.hpp#L45)

Distinct native faces used for visible and invisible glyphs.

<a name="structatlas_1_1ui__text_1_1text__layout_1a2011a1a6d4f4475924a6a41fc45de8cd"></a>

### `missing_glyphs`

```cpp
std::size_t atlas::ui_text::text_layout::missing_glyphs = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/ui_text/include/atlas/ui_text/text_layout.hpp#L46)

Unmapped glyphs emitted by native fallback.

<a name="structatlas_1_1ui__text_1_1text__layout_1a60a642b1fa07297cb2537f8a2008b4cb"></a>

### `family_substituted`

```cpp
bool atlas::ui_text::text_layout::family_substituted = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/ui_text/include/atlas/ui_text/text_layout.hpp#L47)

Requested family was absent from the system collection.

<a name="structatlas_1_1ui__text_1_1text__layout_1a4886ec1bbccbe85c76cbe8252c9e787b"></a>

### `bitmaps`

```cpp
std::vector<glyph_bitmap> atlas::ui_text::text_layout::bitmaps
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/ui_text/include/atlas/ui_text/text_layout.hpp#L48)

Rasterized masks reused within this layout.

<a name="structatlas_1_1ui__text_1_1text__layout_1a4938eaa41b0f7d04e88fc7d1d0534363"></a>

### `glyphs`

```cpp
std::vector<glyph_placement> atlas::ui_text::text_layout::glyphs
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/ui_text/include/atlas/ui_text/text_layout.hpp#L49)

Native run order, with empty masks omitted.

