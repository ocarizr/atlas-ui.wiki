# atlas::ui::scroll_layout

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/c4e2ec55c67ceb116b1552be934c9016fe7577f3/libs/ui/include/atlas/ui/panel_layout.hpp#L15)

One content subtree; enabled axes measure independently of its natural extent.

## Public Attrib

<a name="structatlas_1_1ui_1_1scroll__layout_1a85405cb5f376c89d4df482d7c23fe097"></a>

### `horizontal`

```cpp
bool atlas::ui::scroll_layout::horizontal = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4e2ec55c67ceb116b1552be934c9016fe7577f3/libs/ui/include/atlas/ui/panel_layout.hpp#L17)

Allow horizontal overflow; otherwise use normal slot sizing.

<a name="structatlas_1_1ui_1_1scroll__layout_1a472ecacec54498e6e28cd599cb7624e4"></a>

### `vertical`

```cpp
bool atlas::ui::scroll_layout::vertical = true
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4e2ec55c67ceb116b1552be934c9016fe7577f3/libs/ui/include/atlas/ui/panel_layout.hpp#L18)

Allow vertical overflow.

<a name="structatlas_1_1ui_1_1scroll__layout_1a651bf92ab047f877fae553bf353d1e6c"></a>

### `offset`

```cpp
layout_point atlas::ui::scroll_layout::offset {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4e2ec55c67ceb116b1552be934c9016fe7577f3/libs/ui/include/atlas/ui/panel_layout.hpp#L19)

Finite requested logical position, clamped in the published result.

## Public Func

<a name="structatlas_1_1ui_1_1scroll__layout_1a6881cc18a8f23b6f8558ac8b0fbc5182"></a>

### `operator==`

```cpp
bool atlas::ui::scroll_layout::operator==(const scroll_layout &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4e2ec55c67ceb116b1552be934c9016fe7577f3/libs/ui/include/atlas/ui/panel_layout.hpp#L20)

Exact authored state equality.

