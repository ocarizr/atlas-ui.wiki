# atlas::ui::canvas_slot

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/b3418d1606cc0e6f01b64ba2b0794787d298d748/libs/ui/include/atlas/ui/layout_slot.hpp#L29)

Placement belongs to the parent-child relationship, not the child's panel type.

## Public Attrib

<a name="structatlas_1_1ui_1_1canvas__slot_1a2203b9217821caab2384c2931320988b"></a>

### `horizontal`

```cpp
canvas_axis atlas::ui::canvas_slot::horizontal {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3418d1606cc0e6f01b64ba2b0794787d298d748/libs/ui/include/atlas/ui/layout_slot.hpp#L31)

Defaults to desired size at the content's left edge.

<a name="structatlas_1_1ui_1_1canvas__slot_1a68dccf6232267d34180db497ebbf70ae"></a>

### `vertical`

```cpp
canvas_axis atlas::ui::canvas_slot::vertical {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3418d1606cc0e6f01b64ba2b0794787d298d748/libs/ui/include/atlas/ui/layout_slot.hpp#L32)

Defaults to desired size at the content's top edge.

## Public Func

<a name="structatlas_1_1ui_1_1canvas__slot_1aa2904190a19b6e0b4b876bb52f2ecefc"></a>

### `operator==`

```cpp
bool atlas::ui::canvas_slot::operator==(const canvas_slot &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3418d1606cc0e6f01b64ba2b0794787d298d748/libs/ui/include/atlas/ui/layout_slot.hpp#L33)

Compare both axes.

