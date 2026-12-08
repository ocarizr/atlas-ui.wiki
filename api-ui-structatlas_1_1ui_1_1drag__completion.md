# atlas::ui::drag_completion

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/164b50ed0ce944214cb80c35cf4772ad513522ba/libs/ui/include/atlas/ui/drag_drop.hpp#L129)

Last terminal outcome does not retain application payload data.

## Public Attrib

<a name="structatlas_1_1ui_1_1drag__completion_1a40ec16c99b6bcac0d34c8535594a766e"></a>

### `transfer`

```cpp
std::uint64_t atlas::ui::drag_completion::transfer = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/164b50ed0ce944214cb80c35cf4772ad513522ba/libs/ui/include/atlas/ui/drag_drop.hpp#L131)

Zero for a gesture cancelled before requesting a transfer.

<a name="structatlas_1_1ui_1_1drag__completion_1ab4318f783bd109cc05071424906de79f"></a>

### `committed`

```cpp
bool atlas::ui::drag_completion::committed = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/164b50ed0ce944214cb80c35cf4772ad513522ba/libs/ui/include/atlas/ui/drag_drop.hpp#L132)

True only after application confirmation.

<a name="structatlas_1_1ui_1_1drag__completion_1a210403f59a274194742c777261f23051"></a>

### `reason`

```cpp
drag_cancel_reason atlas::ui::drag_completion::reason = drag_cancel_reason::none
```

[Source](https://github.com/ocarizr/atlas-ui/blob/164b50ed0ce944214cb80c35cf4772ad513522ba/libs/ui/include/atlas/ui/drag_drop.hpp#L133)

Cancellation or success.

