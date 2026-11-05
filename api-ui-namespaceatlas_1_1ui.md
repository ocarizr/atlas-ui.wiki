# atlas::ui

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/d9f5876abfd632cefede1b05eaeefa169258383e/libs/ui/include/atlas/ui/commands.hpp#L15)



- [atlas::ui::boundary_record](api-ui-structatlas_1_1ui_1_1boundary__record)

- [atlas::ui::boundary_relation](api-ui-structatlas_1_1ui_1_1boundary__relation)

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

- [atlas::ui::image_placement](api-ui-structatlas_1_1ui_1_1image__placement)

- [atlas::ui::image_sampling](api-ui-structatlas_1_1ui_1_1image__sampling)

- [atlas::ui::invalidation](api-ui-structatlas_1_1ui_1_1invalidation)

- [atlas::ui::layout_boundaries](api-ui-structatlas_1_1ui_1_1layout__boundaries)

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

- [atlas::ui::paint_engine](api-ui-classatlas_1_1ui_1_1paint__engine)

- [atlas::ui::paint_limits](api-ui-structatlas_1_1ui_1_1paint__limits)

- [atlas::ui::paint_quad](api-ui-structatlas_1_1ui_1_1paint__quad)

- [atlas::ui::paint_snapshot](api-ui-classatlas_1_1ui_1_1paint__snapshot)

- [atlas::ui::paint_statistics](api-ui-structatlas_1_1ui_1_1paint__statistics)

- [atlas::ui::paint_style](api-ui-structatlas_1_1ui_1_1paint__style)

- [atlas::ui::paint_vertex](api-ui-structatlas_1_1ui_1_1paint__vertex)

- [atlas::ui::phase_identity](api-ui-structatlas_1_1ui_1_1phase__identity)

- [atlas::ui::phase_range](api-ui-structatlas_1_1ui_1_1phase__range)

- [atlas::ui::phase_results](api-ui-classatlas_1_1ui_1_1phase__results)

- [atlas::ui::property_write](api-ui-structatlas_1_1ui_1_1property__write)

- [atlas::ui::requested_properties](api-ui-structatlas_1_1ui_1_1requested__properties)

- [atlas::ui::size_box_layout](api-ui-structatlas_1_1ui_1_1size__box__layout)

- [atlas::ui::stack_slot](api-ui-structatlas_1_1ui_1_1stack__slot)

- [atlas::ui::stack_slot_record](api-ui-structatlas_1_1ui_1_1stack__slot__record)

- [atlas::ui::tree_limits](api-ui-structatlas_1_1ui_1_1tree__limits)

- [atlas::ui::vertical_layout](api-ui-structatlas_1_1ui_1_1vertical__layout)

- [atlas::ui::visual_style](api-ui-structatlas_1_1ui_1_1visual__style)

## Enum

<a name="commands_8hpp_1a8ec5356fcc73d1d1b326bbaa96abecca"></a>

### `property`

```cpp
property
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d9f5876abfd632cefede1b05eaeefa169258383e/libs/ui/include/atlas/ui/commands.hpp#L29)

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

<a name="image__fit_8hpp_1a731a31e5949d6ac91e7070b139eea4bb"></a>

### `image_fit`

```cpp
image_fit
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d9f5876abfd632cefede1b05eaeefa169258383e/libs/ui/include/atlas/ui/image_fit.hpp#L11)

Explicit aspect policy independent from source loading.

<a name="image__fit_8hpp_1a731a31e5949d6ac91e7070b139eea4bba7e84944493e379c33782eb1c9ecb82c3"></a>

#### `stretch`

Fill the border without preserving source aspect.

<a name="image__fit_8hpp_1a731a31e5949d6ac91e7070b139eea4bbac58ff5e3a379801b6cc137158d5545fe"></a>

#### `contain`

Center a fully visible source inside the border.

<a name="image__fit_8hpp_1a731a31e5949d6ac91e7070b139eea4bba41d0e299ca1abeb2094852da042165c7"></a>

#### `cover`

Fill the border and crop normalized UVs symmetrically.

<a name="layout__boundary_8hpp_1ac17cd4ba47bfa4112f2d008965abac81"></a>

### `boundary_side`

```cpp
boundary_side
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d9f5876abfd632cefede1b05eaeefa169258383e/libs/ui/include/atlas/ui/layout_boundary.hpp#L12)

Direction is explicit; no mutual constraint equation is inferred.

<a name="layout__boundary_8hpp_1ac17cd4ba47bfa4112f2d008965abac81a632a2406bbcbcd553eec45ac14b40a0a"></a>

#### `after`

Target outer start follows the source outer end plus gap.

<a name="layout__boundary_8hpp_1ac17cd4ba47bfa4112f2d008965abac81a2f44417567bc123bd7c60de8c2a2b444"></a>

#### `before`

Target outer end precedes the source outer start minus gap.

<a name="layout__boundary_8hpp_1abd7d17034c469bfc763b06e919d6ab00"></a>

### `boundary_sizing`

```cpp
boundary_sizing
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d9f5876abfd632cefede1b05eaeefa169258383e/libs/ui/include/atlas/ui/layout_boundary.hpp#L19)

Allocation is independent from the direction of the sibling dependency.

<a name="layout__boundary_8hpp_1abd7d17034c469bfc763b06e919d6ab00a044c671387c06b1c42654a7004f08a26"></a>

#### `desired`

Retain the measured size, including explicit fixed requests.

<a name="layout__boundary_8hpp_1abd7d17034c469bfc763b06e919d6ab00a2626772c17d90cf46be4fe981ff30ac8"></a>

#### `remaining`

Fill toward the parent content edge, subject to own fixed/min/max constraints.

<a name="layout__boundary_8hpp_1a70f22d76a32e255c9a22cc96613dccd5"></a>

### `boundary_overflow`

```cpp
boundary_overflow
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d9f5876abfd632cefede1b05eaeefa169258383e/libs/ui/include/atlas/ui/layout_boundary.hpp#L26)

An impossible parent interval is either explicit overflow or an atomic failure.

<a name="layout__boundary_8hpp_1a70f22d76a32e255c9a22cc96613dccd5ab394126a0e52e75f1e3d535d0fb0d33c"></a>

#### `allow`

Preserve sizes even outside the parent content rectangle; no clipping is implied.

<a name="layout__boundary_8hpp_1a70f22d76a32e255c9a22cc96613dccd5a6bfaf02d9f3b165809fb7f056665a6bd"></a>

#### `reject`

Fail the entire layout when this axis's outer bounds cannot fit.

<a name="layout__slot_8hpp_1a093baa5927545f86cfa452738cfc8ee0"></a>

### `canvas_sizing`

```cpp
canvas_sizing
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d9f5876abfd632cefede1b05eaeefa169258383e/libs/ui/include/atlas/ui/layout_slot.hpp#L11)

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

[Source](https://github.com/ocarizr/atlas-ui/blob/d9f5876abfd632cefede1b05eaeefa169258383e/libs/ui/include/atlas/ui/layout_types.hpp#L48)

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

<a name="paint__engine_8hpp_1a9db5b3a877815b9427bed7666ac2d61c"></a>

### `paint_execution`

```cpp
paint_execution
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d9f5876abfd632cefede1b05eaeefa169258383e/libs/ui/include/atlas/ui/paint_engine.hpp#L29)

Runtime scheduling policy fixed for one paint coordinator instance.

<a name="paint__engine_8hpp_1a9db5b3a877815b9427bed7666ac2d61ca6ec7489017b25b5fff20d353b6d2162e"></a>

#### `sequential`

Default until representative measurements justify parallel work.

<a name="paint__engine_8hpp_1a9db5b3a877815b9427bed7666ac2d61cac5f6f584b79463f58c223f18fef206ef"></a>

#### `roots`

Batch independent root groups; one root stays inline.

<a name="paint__engine_8hpp_1a9db5b3a877815b9427bed7666ac2d61caa0e6aa3f5109dc15b489f628b2f01028"></a>

#### `chunks`

Tessellate bounded contiguous painter ranges after dependency resolution.

<a name="panel__layout_8hpp_1acb3c926fce5ab3a384044841d4e4e31a"></a>

### `canvas_measure`

```cpp
canvas_measure
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d9f5876abfd632cefede1b05eaeefa169258383e/libs/ui/include/atlas/ui/panel_layout.hpp#L46)

Explicitly avoid parent-relative/content-size equations.

<a name="panel__layout_8hpp_1acb3c926fce5ab3a384044841d4e4e31aace668bdd53970633afdd53e88b772919"></a>

#### `intrinsic`

Children do not contribute to desired canvas size.

<a name="panel__layout_8hpp_1acb3c926fce5ab3a384044841d4e4e31aae7dc179a80d477556dc605076ba7737e"></a>

#### `absolute_children`

Include only zero-anchored desired-size children; reject other slots.

<a name="stack__layout_8hpp_1a2645d40ad2cdb6bdc2c545ae9bbf2b73"></a>

### `stack_distribution`

```cpp
stack_distribution
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d9f5876abfd632cefede1b05eaeefa169258383e/libs/ui/include/atlas/ui/stack_layout.hpp#L11)

Allocate only nonnegative free space after border sizes, margins and minimum gaps.

<a name="stack__layout_8hpp_1a2645d40ad2cdb6bdc2c545ae9bbf2b73aea2b2676c28c0db26d39331a336c6b92"></a>

#### `start`

Pack against the leading content edge.

<a name="stack__layout_8hpp_1a2645d40ad2cdb6bdc2c545ae9bbf2b73aadb115059e28d960fa8badfac5516667"></a>

#### `center`

Equal leading/trailing free space.

<a name="stack__layout_8hpp_1a2645d40ad2cdb6bdc2c545ae9bbf2b73a7f021a1415b86f2d013b2618fb31ae53"></a>

#### `end`

Pack against the trailing content edge.

<a name="stack__layout_8hpp_1a2645d40ad2cdb6bdc2c545ae9bbf2b73ac216eee7ecaa1719d5030289ab864826"></a>

#### `space_between`

Extra space only between children; a single child stays at start.

<a name="stack__layout_8hpp_1a2645d40ad2cdb6bdc2c545ae9bbf2b73aa859ffca3c0e583c05a2bf0bd61c50db"></a>

#### `space_around`

Equal interior space, half that amount at each edge.

<a name="stack__layout_8hpp_1a2645d40ad2cdb6bdc2c545ae9bbf2b73a7ec000ed82f3992d7c7a5d007d4253d4"></a>

#### `space_evenly`

Equal interior and edge free space.

<a name="stack__layout_8hpp_1aead4e158194a0b0e491e43daaa683ddb"></a>

### `stack_fill`

```cpp
stack_fill
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d9f5876abfd632cefede1b05eaeefa169258383e/libs/ui/include/atlas/ui/stack_layout.hpp#L22)

Common fixed child requests always retain their size.

<a name="stack__layout_8hpp_1aead4e158194a0b0e491e43daaa683ddba334c4a4c42fdb79d7ebc3e73b517e6f8"></a>

#### `none`

Preserve measured border extents.

<a name="stack__layout_8hpp_1aead4e158194a0b0e491e43daaa683ddba4faf3f7dac80284242e824e45f36be51"></a>

#### `weighted`

Grow automatic axes using child weights, respecting maxima.

<a name="stack__layout_8hpp_1aecc5178a032ecd64e6e5ed64417c7470"></a>

### `stack_overflow`

```cpp
stack_overflow
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d9f5876abfd632cefede1b05eaeefa169258383e/libs/ui/include/atlas/ui/stack_layout.hpp#L29)

Minimum gaps, margins and fixed/minimum extents can still overflow.

<a name="stack__layout_8hpp_1aecc5178a032ecd64e6e5ed64417c7470ab394126a0e52e75f1e3d535d0fb0d33c"></a>

#### `allow`

Keep measured sizes and overflow the trailing edge.

<a name="stack__layout_8hpp_1aecc5178a032ecd64e6e5ed64417c7470a91808da94826016395b10b662ed4363b"></a>

#### `shrink`

Shrink automatic axes using child weights, respecting minima.

## Typedef

<a name="commands_8hpp_1a73fcf0bdeed4c7d20e5de46a1c63be65"></a>

### `property_value`

```cpp
using atlas::ui::property_value = 
std::variant<float, bool, std::monostate>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d9f5876abfd632cefede1b05eaeefa169258383e/libs/ui/include/atlas/ui/commands.hpp#L37)

Monostate restores automatic width/height.

<a name="panel__layout_8hpp_1a308dda09c4e2eca501c0c8582e3bcc35"></a>

### `panel_layout`

```cpp
using atlas::ui::panel_layout = std::variant<overlay_layout, leaf_layout, size_box_layout, horizontal_layout,
                                 vertical_layout, canvas_layout>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d9f5876abfd632cefede1b05eaeefa169258383e/libs/ui/include/atlas/ui/panel_layout.hpp#L58)

Closed typed policies.

## Func

<a name="image__fit_8hpp_1a5eb6ccd873a51364e38f9ca5023885d2"></a>

### `fit_image`

```cpp
image_placement atlas::ui::fit_image(layout_rect bounds, image_sampling sampling, layout_rect uv={0, 0, 1, 1})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d9f5876abfd632cefede1b05eaeefa169258383e/libs/ui/include/atlas/ui/image_fit.hpp#L32)

Validate and resolve a centered image into logical bounds and source UVs.

Validate inputs and resolve centered aspect fitting, including zero destination extents.

<a name="paint__engine_8hpp_1a85010596993f19b19f094b49ccbbdb53"></a>

### `intersect_clip`

```cpp
layout_rect atlas::ui::intersect_clip(layout_rect a, layout_rect b)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d9f5876abfd632cefede1b05eaeefa169258383e/libs/ui/include/atlas/ui/paint_engine.hpp#L87)

Checked rectangular intersection.

<a name="visual__style_8hpp_1ac11436245f2aee7141e8d4b4dc8d80d2"></a>

### `resolve_transform_origin`

```cpp
layout_point atlas::ui::resolve_transform_origin(layout_rect bounds, visual_style visual={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d9f5876abfd632cefede1b05eaeefa169258383e/libs/ui/include/atlas/ui/visual_style.hpp#L24)

Resolve an untransformed border pivot.

