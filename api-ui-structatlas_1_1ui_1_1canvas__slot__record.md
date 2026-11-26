# atlas::ui::canvas_slot_record

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/0d725ebdbd9158ac5a16b3b0fac4ac72e5649329/libs/ui/include/atlas/ui/layout_slot.hpp#L36)

Immutable snapshot entry in ascending live-slot order.

## Public Attrib

<a name="structatlas_1_1ui_1_1canvas__slot__record_1a88e6302ed848463ae3fd5ea34b85f878"></a>

### `target`

```cpp
element_handle atlas::ui::canvas_slot_record::target
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0d725ebdbd9158ac5a16b3b0fac4ac72e5649329/libs/ui/include/atlas/ui/layout_slot.hpp#L38)

Exact child identity at capture.

<a name="structatlas_1_1ui_1_1canvas__slot__record_1a09fb91cce26583017454132e7b2790fb"></a>

### `slot`

```cpp
canvas_slot atlas::ui::canvas_slot_record::slot
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0d725ebdbd9158ac5a16b3b0fac4ac72e5649329/libs/ui/include/atlas/ui/layout_slot.hpp#L39)

Explicit override; default slots need no sparse record.

