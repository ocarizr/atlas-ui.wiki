# atlas::ui

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/9c3e71bfb9d8d0d43e870465ae31b90524a7b7c4/libs/ui/include/atlas/ui/commands.hpp#L15)



- [atlas::ui::canvas_axis](api-ui-structatlas_1_1ui_1_1canvas__axis)

- [atlas::ui::canvas_layout](api-ui-structatlas_1_1ui_1_1canvas__layout)

- [atlas::ui::canvas_slot](api-ui-structatlas_1_1ui_1_1canvas__slot)

- [atlas::ui::canvas_slot_record](api-ui-structatlas_1_1ui_1_1canvas__slot__record)

- [atlas::ui::command_batch](api-ui-classatlas_1_1ui_1_1command__batch)

- [atlas::ui::command_buffer](api-ui-classatlas_1_1ui_1_1command__buffer)

- [atlas::ui::command_conflict](api-ui-structatlas_1_1ui_1_1command__conflict)

- [atlas::ui::command_limits](api-ui-structatlas_1_1ui_1_1command__limits)

- [atlas::ui::element_handle](api-ui-structatlas_1_1ui_1_1element__handle)

- [atlas::ui::element_record](api-ui-structatlas_1_1ui_1_1element__record)

- [atlas::ui::element_snapshot](api-ui-classatlas_1_1ui_1_1element__snapshot)

- [atlas::ui::element_tree](api-ui-classatlas_1_1ui_1_1element__tree)

- [atlas::ui::frame_executor](api-ui-classatlas_1_1ui_1_1frame__executor)

- [atlas::ui::frame_limits](api-ui-structatlas_1_1ui_1_1frame__limits)

- [atlas::ui::frame_statistics](api-ui-structatlas_1_1ui_1_1frame__statistics)

- [atlas::ui::horizontal_layout](api-ui-structatlas_1_1ui_1_1horizontal__layout)

- [atlas::ui::invalidation](api-ui-structatlas_1_1ui_1_1invalidation)

- [atlas::ui::layout_constraints](api-ui-structatlas_1_1ui_1_1layout__constraints)

- [atlas::ui::layout_engine](api-ui-classatlas_1_1ui_1_1layout__engine)

- [atlas::ui::layout_extent](api-ui-structatlas_1_1ui_1_1layout__extent)

- [atlas::ui::layout_geometry](api-ui-structatlas_1_1ui_1_1layout__geometry)

- [atlas::ui::layout_insets](api-ui-structatlas_1_1ui_1_1layout__insets)

- [atlas::ui::layout_item](api-ui-structatlas_1_1ui_1_1layout__item)

- [atlas::ui::layout_limits](api-ui-structatlas_1_1ui_1_1layout__limits)

- [atlas::ui::layout_point](api-ui-structatlas_1_1ui_1_1layout__point)

- [atlas::ui::layout_rect](api-ui-structatlas_1_1ui_1_1layout__rect)

- [atlas::ui::layout_snapshot](api-ui-classatlas_1_1ui_1_1layout__snapshot)

- [atlas::ui::layout_statistics](api-ui-structatlas_1_1ui_1_1layout__statistics)

- [atlas::ui::layout_style](api-ui-structatlas_1_1ui_1_1layout__style)

- [atlas::ui::leaf_layout](api-ui-structatlas_1_1ui_1_1leaf__layout)

- [atlas::ui::overlay_layout](api-ui-structatlas_1_1ui_1_1overlay__layout)

- [atlas::ui::phase_identity](api-ui-structatlas_1_1ui_1_1phase__identity)

- [atlas::ui::phase_range](api-ui-structatlas_1_1ui_1_1phase__range)

- [atlas::ui::phase_results](api-ui-classatlas_1_1ui_1_1phase__results)

- [atlas::ui::property_write](api-ui-structatlas_1_1ui_1_1property__write)

- [atlas::ui::requested_properties](api-ui-structatlas_1_1ui_1_1requested__properties)

- [atlas::ui::size_box_layout](api-ui-structatlas_1_1ui_1_1size__box__layout)

- [atlas::ui::tree_limits](api-ui-structatlas_1_1ui_1_1tree__limits)

- [atlas::ui::vertical_layout](api-ui-structatlas_1_1ui_1_1vertical__layout)

- [atlas::ui::visual_style](api-ui-structatlas_1_1ui_1_1visual__style)

## Enum

<a name="commands_8hpp_1a8ec5356fcc73d1d1b326bbaa96abecca"></a>

### `property`

```cpp
property
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c3e71bfb9d8d0d43e870465ae31b90524a7b7c4/libs/ui/include/atlas/ui/commands.hpp#L29)

Initial absolute property vocabulary; actions and relative deltas are separate contracts.

<a name="commands_8hpp_1a8ec5356fcc73d1d1b326bbaa96abeccaaeaae26a6fb20ed3ef54fb23bfa0b1fcc"></a>

#### `width`

Finite nonnegative requested width.

<a name="commands_8hpp_1a8ec5356fcc73d1d1b326bbaa96abeccaab435e227d5dd201e1768b2bcb2e0aa81"></a>

#### `height`

Finite nonnegative requested height.

<a name="commands_8hpp_1a8ec5356fcc73d1d1b326bbaa96abeccaaa44359421a97c76c01b5dd673f421fdd"></a>

#### `opacity`

Finite normalized opacity in [0, 1].

<a name="commands_8hpp_1a8ec5356fcc73d1d1b326bbaa96abeccaa46cf0e59759c9b7f1112ca4b174343ef"></a>

#### `visible`

Boolean visibility request.

<a name="layout__slot_8hpp_1a093baa5927545f86cfa452738cfc8ee0"></a>

### `canvas_sizing`

```cpp
canvas_sizing
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c3e71bfb9d8d0d43e870465ae31b90524a7b7c4/libs/ui/include/atlas/ui/layout_slot.hpp#L11)

Common fixed requests take precedence over a stretched canvas slot.

<a name="layout__slot_8hpp_1a093baa5927545f86cfa452738cfc8ee0a044c671387c06b1c42654a7004f08a26"></a>

#### `desired`

Use the child's measured border size, without parent-space capping.

<a name="layout__slot_8hpp_1a093baa5927545f86cfa452738cfc8ee0a7e84944493e379c33782eb1c9ecb82c3"></a>

#### `stretch`

Fill the anchor interval unless the child axis is explicitly fixed.

<a name="layout__types_8hpp_1aef972c999e2be604ce45a48f3334fc56"></a>

### `layout_alignment`

```cpp
layout_alignment
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c3e71bfb9d8d0d43e870465ae31b90524a7b7c4/libs/ui/include/atlas/ui/layout_types.hpp#L48)

Own alignment inside a parent slot, after margins.

<a name="layout__types_8hpp_1aef972c999e2be604ce45a48f3334fc56a7e84944493e379c33782eb1c9ecb82c3"></a>

#### `stretch`

Fill available space unless the axis has a fixed request.

<a name="layout__types_8hpp_1aef972c999e2be604ce45a48f3334fc56aea2b2676c28c0db26d39331a336c6b92"></a>

#### `start`

Natural desired size at the leading edge.

<a name="layout__types_8hpp_1aef972c999e2be604ce45a48f3334fc56aadb115059e28d960fa8badfac5516667"></a>

#### `center`

Natural desired size centered in the slot.

<a name="layout__types_8hpp_1aef972c999e2be604ce45a48f3334fc56a7f021a1415b86f2d013b2618fb31ae53"></a>

#### `end`

Natural desired size at the trailing edge.

<a name="panel__layout_8hpp_1acb3c926fce5ab3a384044841d4e4e31a"></a>

### `canvas_measure`

```cpp
canvas_measure
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c3e71bfb9d8d0d43e870465ae31b90524a7b7c4/libs/ui/include/atlas/ui/panel_layout.hpp#L39)

Explicitly avoid parent-relative/content-size equations.

<a name="panel__layout_8hpp_1acb3c926fce5ab3a384044841d4e4e31aace668bdd53970633afdd53e88b772919"></a>

#### `intrinsic`

Children do not contribute to desired canvas size.

<a name="panel__layout_8hpp_1acb3c926fce5ab3a384044841d4e4e31aae7dc179a80d477556dc605076ba7737e"></a>

#### `absolute_children`

Include only zero-anchored desired-size children; reject other slots.

## Typedef

<a name="commands_8hpp_1a73fcf0bdeed4c7d20e5de46a1c63be65"></a>

### `property_value`

```cpp
using atlas::ui::property_value = 
std::variant<float, bool, std::monostate>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c3e71bfb9d8d0d43e870465ae31b90524a7b7c4/libs/ui/include/atlas/ui/commands.hpp#L37)

Monostate restores automatic width/height.

<a name="panel__layout_8hpp_1a308dda09c4e2eca501c0c8582e3bcc35"></a>

### `panel_layout`

```cpp
using atlas::ui::panel_layout = std::variant<overlay_layout, leaf_layout, size_box_layout, horizontal_layout,
                                 vertical_layout, canvas_layout>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c3e71bfb9d8d0d43e870465ae31b90524a7b7c4/libs/ui/include/atlas/ui/panel_layout.hpp#L51)

Closed typed policies.

## Func

<a name="visual__style_8hpp_1ac11436245f2aee7141e8d4b4dc8d80d2"></a>

### `resolve_transform_origin`

```cpp
layout_point atlas::ui::resolve_transform_origin(layout_rect bounds, visual_style visual={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c3e71bfb9d8d0d43e870465ae31b90524a7b7c4/libs/ui/include/atlas/ui/visual_style.hpp#L24)

Resolve an untransformed border pivot.

