# atlas::ui::scroll_item

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/a7b8de968bb41a6f931b30175a4ff14df8d65c91/libs/ui/include/atlas/ui/layout_types.hpp#L103)

Sparse output allocated only for scroll owners, in ascending live-slot order.

## Public Attrib

<a name="structatlas_1_1ui_1_1scroll__item_1a9b660d708c9adbd7f37a1db7bf3c3737"></a>

### `target`

```cpp
element_handle atlas::ui::scroll_item::target
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a7b8de968bb41a6f931b30175a4ff14df8d65c91/libs/ui/include/atlas/ui/layout_types.hpp#L105)

Generation/session-bearing viewport identity.

<a name="structatlas_1_1ui_1_1scroll__item_1a3715daa7ed1ae5ad59c2946b005a836b"></a>

### `geometry`

```cpp
scroll_geometry atlas::ui::scroll_item::geometry
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a7b8de968bb41a6f931b30175a4ff14df8d65c91/libs/ui/include/atlas/ui/layout_types.hpp#L106)

Retained values without live tree references.

## Public Func

<a name="structatlas_1_1ui_1_1scroll__item_1ac466dae9ca88f5d83ba48e06f2ae3ee4"></a>

### `operator==`

```cpp
bool atlas::ui::scroll_item::operator==(const scroll_item &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a7b8de968bb41a6f931b30175a4ff14df8d65c91/libs/ui/include/atlas/ui/layout_types.hpp#L107)

Exact identity and value equality.

