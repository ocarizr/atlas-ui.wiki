# atlas::ui_text

[Library index](library-ui_text)

[Source](https://github.com/ocarizr/atlas-ui/blob/450d6106a2294cef741ac75336838cf15ebc423e/libs/ui_text/include/atlas/ui_text/glyph_atlas.hpp#L9)



- [atlas::ui_text::atlas_glyph](api-ui_text-structatlas_1_1ui__text_1_1atlas__glyph)

- [atlas::ui_text::atlas_limits](api-ui_text-structatlas_1_1ui__text_1_1atlas__limits)

- [atlas::ui_text::atlas_page](api-ui_text-structatlas_1_1ui__text_1_1atlas__page)

- [atlas::ui_text::glyph_atlas](api-ui_text-classatlas_1_1ui__text_1_1glyph__atlas)

- [atlas::ui_text::glyph_bitmap](api-ui_text-structatlas_1_1ui__text_1_1glyph__bitmap)

- [atlas::ui_text::glyph_placement](api-ui_text-structatlas_1_1ui__text_1_1glyph__placement)

- [atlas::ui_text::localized_label](api-ui_text-classatlas_1_1ui__text_1_1localized__label)

- [atlas::ui_text::localized_layout](api-ui_text-structatlas_1_1ui__text_1_1localized__layout)

- [atlas::ui_text::paint_label](api-ui_text-structatlas_1_1ui__text_1_1paint__label)

- [atlas::ui_text::text_layout](api-ui_text-structatlas_1_1ui__text_1_1text__layout)

- [atlas::ui_text::text_request](api-ui_text-structatlas_1_1ui__text_1_1text__request)

- [atlas::ui_text::uploaded_atlas](api-ui_text-classatlas_1_1ui__text_1_1uploaded__atlas)

## Func

<a name="paint_8hpp_1aaf7b5a411bc7adab521ba42a5f74836a"></a>

### `glyph_quads`

```cpp
std::vector< ui::paint_quad > atlas::ui_text::glyph_quads(const glyph_atlas &atlas, const paint_label &label)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/450d6106a2294cef741ac75336838cf15ebc423e/libs/ui_text/include/atlas/ui_text/paint.hpp#L22)

Emit ordered textured quads that can be interleaved with other UI paint.

<a name="text__layout_8hpp_1a0e19376292ac8bdcec363c271f63ada6"></a>

### `available`

```cpp
bool atlas::ui_text::available() noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/450d6106a2294cef741ac75336838cf15ebc423e/libs/ui_text/include/atlas/ui_text/text_layout.hpp#L53)

Report whether this build includes the native shaping backend.

<a name="text__layout_8hpp_1a85dc25d9f1a1a9bd5128eaba97376b48"></a>

### `shape`

```cpp
text_layout atlas::ui_text::shape(const text_request &request, const diagnostics::services &sinks={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/450d6106a2294cef741ac75336838cf15ebc423e/libs/ui_text/include/atlas/ui_text/text_layout.hpp#L55)

Shape and rasterize one bounded label synchronously using the installed font collection.

