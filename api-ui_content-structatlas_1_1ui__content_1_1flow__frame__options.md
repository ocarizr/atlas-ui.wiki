# atlas::ui_content::flow_frame_options

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/71ca0098b518a51deef2ddee2c29d2a96df0ac28/libs/ui_content/include/atlas/ui_content/flow_viewport.hpp#L13)

Explicit host clock and semantic Back mapping avoid interchangeable scalar arguments.

## Public Attrib

<a name="structatlas_1_1ui__content_1_1flow__frame__options_1ad5852293dabff16513ec4fbc977b334f"></a>

### `delta_seconds`

```cpp
float atlas::ui_content::flow_frame_options::delta_seconds = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/71ca0098b518a51deef2ddee2c29d2a96df0ac28/libs/ui_content/include/atlas/ui_content/flow_viewport.hpp#L15)

Finite nonnegative monotonic elapsed time.

<a name="structatlas_1_1ui__content_1_1flow__frame__options_1ae6c2c520b60aaf15d1ec913fcda23a0d"></a>

### `back_action`

```cpp
std::uint32_t atlas::ui_content::flow_frame_options::back_action = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/71ca0098b518a51deef2ddee2c29d2a96df0ac28/libs/ui_content/include/atlas/ui_content/flow_viewport.hpp#L16)

Optional performed semantic action; Escape also works.

<a name="structatlas_1_1ui__content_1_1flow__frame__options_1a5e48695b543e4292937daa6e940526da"></a>

### `accessibility`

```cpp
ui::accessibility_frame* atlas::ui_content::flow_frame_options::accessibility =
nullptr
```

[Source](https://github.com/ocarizr/atlas-ui/blob/71ca0098b518a51deef2ddee2c29d2a96df0ac28/libs/ui_content/include/atlas/ui_content/flow_viewport.hpp#L17)

Borrow active-window composition this frame.

<a name="structatlas_1_1ui__content_1_1flow__frame__options_1a58eef5d3bf60354a3c0e6c76c652c9c1"></a>

### `accessible_text`

```cpp
ui::accessible_text atlas::ui_content::flow_frame_options::accessible_text {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/71ca0098b518a51deef2ddee2c29d2a96df0ac28/libs/ui_content/include/atlas/ui_content/flow_viewport.hpp#L19)

Owner resolver; no native query invokes it.

