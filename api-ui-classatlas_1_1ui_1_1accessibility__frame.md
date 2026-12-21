# atlas::ui::accessibility_frame

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/ui/include/atlas/ui/accessibility_frame.hpp#L11)

Borrow a window channel for one serial frame; no input or native pointers are retained.

## Public Func

<a name="classatlas_1_1ui_1_1accessibility__frame_1a500ddb3ba08165f72d2866be6ea98153"></a>

### `accessibility_frame`

```cpp
atlas::ui::accessibility_frame::accessibility_frame(accessibility::channel &channel, accessibility_view coordinates={}, std::uint64_t focus_owner=0)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/ui/include/atlas/ui/accessibility_frame.hpp#L14)

Drain ready requests on their owner.

<a name="classatlas_1_1ui_1_1accessibility__frame_1ae1779ec217ec4529c13b04a0b42b46cf"></a>

### `route`

```cpp
void atlas::ui::accessibility_frame::route(input_session &input)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/ui/include/atlas/ui/accessibility_frame.hpp#L16)

Revalidate requests in an already open input phase.

<a name="classatlas_1_1ui_1_1accessibility__frame_1a5bdfae755f2f295365e886946c91c769"></a>

### `capture`

```cpp
void atlas::ui::accessibility_frame::capture(input_session &input, const accessible_text &resolve={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/ui/include/atlas/ui/accessibility_frame.hpp#L18)

Capture after input and before closing the matching presentation phase.

<a name="classatlas_1_1ui_1_1accessibility__frame_1a099771a987948389058121ae3f3286ef"></a>

### `publish`

```cpp
void atlas::ui::accessibility_frame::publish()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/ui/include/atlas/ui/accessibility_frame.hpp#L19)

Normalize focus and atomically replace only changed semantic values.

<a name="classatlas_1_1ui_1_1accessibility__frame_1a89a23a631488258fa5f12bfc320bf9c4"></a>

### `focus_owner`

```cpp
std::uint64_t atlas::ui::accessibility_frame::focus_owner() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/ui/include/atlas/ui/accessibility_frame.hpp#L20)

Retain this value between application frames.

<a name="classatlas_1_1ui_1_1accessibility__frame_1a656fe7fd5b2852eebaa87e9b546d7190"></a>

### `focus_owner`

```cpp
void atlas::ui::accessibility_frame::focus_owner(std::uint64_t session) noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/ui/include/atlas/ui/accessibility_frame.hpp#L22)

Transfer a rebuilt host's focus namespace.

<a name="classatlas_1_1ui_1_1accessibility__frame_1a1d0875cfc7601ab34a04271f851a3f40"></a>

### `requests`

```cpp
std::span< const accessibility::request > atlas::ui::accessibility_frame::requests() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/ui/include/atlas/ui/accessibility_frame.hpp#L23)

Borrow this frame only.

<a name="classatlas_1_1ui_1_1accessibility__frame_1a8c493fb7cb466a837e5866aa748b8d86"></a>

### `clear`

```cpp
void atlas::ui::accessibility_frame::clear()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/ui/include/atlas/ui/accessibility_frame.hpp#L24)

Suppress all views when minimized, replaced or unavailable.

<a name="classatlas_1_1ui_1_1accessibility__frame_1a0ad01575365f26c4744a10e7d0641fa1"></a>

### `checkpoint`

```cpp
std::size_t atlas::ui::accessibility_frame::checkpoint() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/ui/include/atlas/ui/accessibility_frame.hpp#L26)

Mark contributions before a replaceable view group.

<a name="classatlas_1_1ui_1_1accessibility__frame_1a44e73f9d1dfc031b333d7f9e4b0bfcbf"></a>

### `rollback`

```cpp
void atlas::ui::accessibility_frame::rollback(std::size_t checkpoint)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/ui/include/atlas/ui/accessibility_frame.hpp#L27)

Retire a replaced group's captured identities.

