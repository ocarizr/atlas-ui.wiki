# atlas::ui::layout_item

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/2f82e8c27cfb02e58275ac6eb75dd462436e682e/libs/ui/include/atlas/ui/layout_types.hpp#L77)

Immutable numeric value associated with a generation-bearing identity.

## Public Attrib

<a name="structatlas_1_1ui_1_1layout__item_1acde485a2f823a5191bc7f4ec9ccac147"></a>

### `target`

```cpp
element_handle atlas::ui::layout_item::target
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2f82e8c27cfb02e58275ac6eb75dd462436e682e/libs/ui/include/atlas/ui/layout_types.hpp#L79)

Exact captured identity.

<a name="structatlas_1_1ui_1_1layout__item_1ad77bdd5ae05ff719a486d4382163fba8"></a>

### `geometry`

```cpp
layout_geometry atlas::ui::layout_item::geometry
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2f82e8c27cfb02e58275ac6eb75dd462436e682e/libs/ui/include/atlas/ui/layout_types.hpp#L80)

Owned numeric output without registry pointers.

## Public Func

<a name="structatlas_1_1ui_1_1layout__item_1a9715dd0336b57aa2ec9e950a8cb90101"></a>

### `operator==`

```cpp
bool atlas::ui::layout_item::operator==(const layout_item &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2f82e8c27cfb02e58275ac6eb75dd462436e682e/libs/ui/include/atlas/ui/layout_types.hpp#L81)

Compare identity and geometry.

