# atlas::ui::scrollbar_style

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/ui/include/atlas/ui/scrollbar.hpp#L18)

Sparse link from a chrome element outside the viewport subtree to its scroll owner.

## Public Attrib

<a name="structatlas_1_1ui_1_1scrollbar__style_1aeb9b826f5b4e996623ef5ed5c629d20e"></a>

### `viewport`

```cpp
element_handle atlas::ui::scrollbar_style::viewport {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/ui/include/atlas/ui/scrollbar.hpp#L20)

Exact live scroll-owner identity, never a path or pointer.

<a name="structatlas_1_1ui_1_1scrollbar__style_1a45af851707128a11313c9c8eeb887ae8"></a>

### `axis`

```cpp
scroll_axis atlas::ui::scrollbar_style::axis = scroll_axis::vertical
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/ui/include/atlas/ui/scrollbar.hpp#L21)

Logical axis controlled by the track.

<a name="structatlas_1_1ui_1_1scrollbar__style_1a3647a27a6456ebcfa0a21bf92805cdf0"></a>

### `minimum_thumb`

```cpp
float atlas::ui::scrollbar_style::minimum_thumb = 12
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/ui/include/atlas/ui/scrollbar.hpp#L22)

Finite nonnegative logical minimum, capped by track length.

<a name="structatlas_1_1ui_1_1scrollbar__style_1a57c331bb94ce15dae72ddecae87a79b3"></a>

### `hide_when_zero`

```cpp
bool atlas::ui::scrollbar_style::hide_when_zero = true
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/ui/include/atlas/ui/scrollbar.hpp#L23)

Hide the chrome subtree when its axis has no range.

<a name="structatlas_1_1ui_1_1scrollbar__style_1a0048a4b4d082d62e1731a25a933c5dc6"></a>

### `color`

```cpp
std::array<float, 4> atlas::ui::scrollbar_style::color {0.7f, 0.7f, 0.7f, 1}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/ui/include/atlas/ui/scrollbar.hpp#L24)

Solid straight-alpha thumb tint.

## Public Func

<a name="structatlas_1_1ui_1_1scrollbar__style_1a678ce03b2b14fbc7f1dc05a7c372597a"></a>

### `operator==`

```cpp
bool atlas::ui::scrollbar_style::operator==(const scrollbar_style &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/ui/include/atlas/ui/scrollbar.hpp#L25)

Exact authored link equality.

