# atlas::ui

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/92946b9b79da8f9f1a6ef88c16ccee9ad8204fa2/libs/ui/include/atlas/ui/commands.hpp#L15)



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

- [atlas::ui::invalidation](api-ui-structatlas_1_1ui_1_1invalidation)

- [atlas::ui::layout_constraints](api-ui-structatlas_1_1ui_1_1layout__constraints)

- [atlas::ui::layout_engine](api-ui-classatlas_1_1ui_1_1layout__engine)

- [atlas::ui::layout_extent](api-ui-structatlas_1_1ui_1_1layout__extent)

- [atlas::ui::layout_geometry](api-ui-structatlas_1_1ui_1_1layout__geometry)

- [atlas::ui::layout_insets](api-ui-structatlas_1_1ui_1_1layout__insets)

- [atlas::ui::layout_item](api-ui-structatlas_1_1ui_1_1layout__item)

- [atlas::ui::layout_limits](api-ui-structatlas_1_1ui_1_1layout__limits)

- [atlas::ui::layout_rect](api-ui-structatlas_1_1ui_1_1layout__rect)

- [atlas::ui::layout_snapshot](api-ui-classatlas_1_1ui_1_1layout__snapshot)

- [atlas::ui::layout_statistics](api-ui-structatlas_1_1ui_1_1layout__statistics)

- [atlas::ui::layout_style](api-ui-structatlas_1_1ui_1_1layout__style)

- [atlas::ui::phase_identity](api-ui-structatlas_1_1ui_1_1phase__identity)

- [atlas::ui::phase_range](api-ui-structatlas_1_1ui_1_1phase__range)

- [atlas::ui::phase_results](api-ui-classatlas_1_1ui_1_1phase__results)

- [atlas::ui::property_write](api-ui-structatlas_1_1ui_1_1property__write)

- [atlas::ui::requested_properties](api-ui-structatlas_1_1ui_1_1requested__properties)

- [atlas::ui::tree_limits](api-ui-structatlas_1_1ui_1_1tree__limits)

## Enum

<a name="commands_8hpp_1a8ec5356fcc73d1d1b326bbaa96abecca"></a>

### `property`

```cpp
property
```

[Source](https://github.com/ocarizr/atlas-ui/blob/92946b9b79da8f9f1a6ef88c16ccee9ad8204fa2/libs/ui/include/atlas/ui/commands.hpp#L29)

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

<a name="layout__types_8hpp_1abdb4d99a9526f3634dd0f97642b0af22"></a>

### `layout_kind`

```cpp
layout_kind
```

[Source](https://github.com/ocarizr/atlas-ui/blob/92946b9b79da8f9f1a6ef88c16ccee9ad8204fa2/libs/ui/include/atlas/ui/layout_types.hpp#L48)

Basic containers without implicit flex weighting or clipping.

<a name="layout__types_8hpp_1abdb4d99a9526f3634dd0f97642b0af22abab4ff04cc14af66e4d42c85f888cfe6"></a>

#### `leaf`

Intrinsic content without children.

<a name="layout__types_8hpp_1abdb4d99a9526f3634dd0f97642b0af22a999cc36a58c7f32fe9484aec653fd340"></a>

#### `size_box`

At most one child.

<a name="layout__types_8hpp_1abdb4d99a9526f3634dd0f97642b0af22a380e537acdaedd487ca1adb49d020f7e"></a>

#### `overlay`

Children share a content slot; default generic element.

<a name="layout__types_8hpp_1abdb4d99a9526f3634dd0f97642b0af22a4505cad087312551a6fbbe6ebe163e0f"></a>

#### `horizontal`

Natural-width slots with cross-axis alignment.

<a name="layout__types_8hpp_1abdb4d99a9526f3634dd0f97642b0af22ae6dec152d6a941fccb0a5e8cc2579cc3"></a>

#### `vertical`

Natural-height slots with cross-axis alignment.

<a name="layout__types_8hpp_1aef972c999e2be604ce45a48f3334fc56"></a>

### `layout_alignment`

```cpp
layout_alignment
```

[Source](https://github.com/ocarizr/atlas-ui/blob/92946b9b79da8f9f1a6ef88c16ccee9ad8204fa2/libs/ui/include/atlas/ui/layout_types.hpp#L57)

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

## Typedef

<a name="commands_8hpp_1a73fcf0bdeed4c7d20e5de46a1c63be65"></a>

### `property_value`

```cpp
using atlas::ui::property_value = 
std::variant<float, bool, std::monostate>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/92946b9b79da8f9f1a6ef88c16ccee9ad8204fa2/libs/ui/include/atlas/ui/commands.hpp#L37)

Monostate restores automatic width/height.

