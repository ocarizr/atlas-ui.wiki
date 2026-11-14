# atlas::ui_text::glyph_atlas

[Library index](library-ui_text)

[Source](https://github.com/ocarizr/atlas-ui/blob/310f09f6c0123609eb45395db8af72ad50ff838e/libs/ui_text/include/atlas/ui_text/glyph_atlas.hpp#L33)

A successful atlas owns every input label's glyph mapping and page pixels.

## Public Static Func

<a name="classatlas_1_1ui__text_1_1glyph__atlas_1a64d468923a186a1f027315a56435ed68"></a>

### `pack`

```cpp
static glyph_atlas atlas::ui_text::glyph_atlas::pack(std::span< const text_layout > labels, atlas_limits limits={}, const diagnostics::services &sinks={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/310f09f6c0123609eb45395db8af72ad50ff838e/libs/ui_text/include/atlas/ui_text/glyph_atlas.hpp#L37)

Pack in input order, deduplicate masks, and fail atomically at the page budget.

## Public Func

<a name="classatlas_1_1ui__text_1_1glyph__atlas_1acde40dc1820a40583af87071749a32ca"></a>

### `side`

```cpp
std::uint32_t atlas::ui_text::glyph_atlas::side() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/310f09f6c0123609eb45395db8af72ad50ff838e/libs/ui_text/include/atlas/ui_text/glyph_atlas.hpp#L40)

Shared square page size.

<a name="classatlas_1_1ui__text_1_1glyph__atlas_1a120744db8a444ee73a42ff4a36b824d8"></a>

### `pages`

```cpp
std::span< const atlas_page > atlas::ui_text::glyph_atlas::pages() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/310f09f6c0123609eb45395db8af72ad50ff838e/libs/ui_text/include/atlas/ui_text/glyph_atlas.hpp#L41)

Borrow immutable pixels.

<a name="classatlas_1_1ui__text_1_1glyph__atlas_1aa8b44e8b857da787f8077b300ef2d3a4"></a>

### `label`

```cpp
std::span< const atlas_glyph > atlas::ui_text::glyph_atlas::label(std::size_t index) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/310f09f6c0123609eb45395db8af72ad50ff838e/libs/ui_text/include/atlas/ui_text/glyph_atlas.hpp#L43)

Borrow one label.

