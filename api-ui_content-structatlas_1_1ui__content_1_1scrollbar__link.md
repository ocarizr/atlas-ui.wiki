# atlas::ui_content::scrollbar_link

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/2b8d64a6da7d863a20ef8eee8a1926e50bae4d2d/libs/ui_content/include/atlas/ui_content/document.hpp#L73)

Authored chrome reference resolved to a typed viewport handle during construction.

## Public Attrib

<a name="structatlas_1_1ui__content_1_1scrollbar__link_1a6d1bb3b7b1f8ce8ed761915b62bbe4d8"></a>

### `viewport`

```cpp
std::string atlas::ui_content::scrollbar_link::viewport
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2b8d64a6da7d863a20ef8eee8a1926e50bae4d2d/libs/ui_content/include/atlas/ui_content/document.hpp#L75)

Document-local scroll-owner ID, including forward references.

<a name="structatlas_1_1ui__content_1_1scrollbar__link_1a9716940c96f849471e6e495bafba48d2"></a>

### `axis`

```cpp
ui::scroll_axis atlas::ui_content::scrollbar_link::axis = ui::scroll_axis::vertical
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2b8d64a6da7d863a20ef8eee8a1926e50bae4d2d/libs/ui_content/include/atlas/ui_content/document.hpp#L76)

Controlled axis.

<a name="structatlas_1_1ui__content_1_1scrollbar__link_1a615d070ba70cf4e3963d8cbaed80eab4"></a>

### `minimum_thumb`

```cpp
float atlas::ui_content::scrollbar_link::minimum_thumb = 12
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2b8d64a6da7d863a20ef8eee8a1926e50bae4d2d/libs/ui_content/include/atlas/ui_content/document.hpp#L77)

Logical minimum thumb length.

<a name="structatlas_1_1ui__content_1_1scrollbar__link_1aef1b29ccc7d57b7e11789fbb5d7e7b62"></a>

### `hide_when_zero`

```cpp
bool atlas::ui_content::scrollbar_link::hide_when_zero = true
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2b8d64a6da7d863a20ef8eee8a1926e50bae4d2d/libs/ui_content/include/atlas/ui_content/document.hpp#L78)

Hide chrome when content fits.

<a name="structatlas_1_1ui__content_1_1scrollbar__link_1a1f80d00639f828df37e849047c0c3292"></a>

### `color`

```cpp
std::array<float, 4> atlas::ui_content::scrollbar_link::color {0.7f, 0.7f, 0.7f, 1}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2b8d64a6da7d863a20ef8eee8a1926e50bae4d2d/libs/ui_content/include/atlas/ui_content/document.hpp#L79)

Solid thumb color.

