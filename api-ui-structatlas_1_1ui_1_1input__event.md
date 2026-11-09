# atlas::ui::input_event

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/9c421606d7e0399209a2a6d62659a60ff631a101/libs/ui/include/atlas/ui/input_session.hpp#L25)

Value-only, replayable primary-pointer/key packet; no platform or device ownership.

## Public Attrib

<a name="structatlas_1_1ui_1_1input__event_1a9403eb21369b43508584e56942253659"></a>

### `kind`

```cpp
input_kind atlas::ui::input_event::kind = input_kind::pointer_move
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c421606d7e0399209a2a6d62659a60ff631a101/libs/ui/include/atlas/ui/input_session.hpp#L27)

Validated before any batch callbacks.

<a name="structatlas_1_1ui_1_1input__event_1a2d44bfcecf4ad529cef0ba65214dccf6"></a>

### `position`

```cpp
layout_point atlas::ui::input_event::position {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c421606d7e0399209a2a6d62659a60ff631a101/libs/ui/include/atlas/ui/input_session.hpp#L28)

Logical viewport coordinates; may lie outside the viewport.

<a name="structatlas_1_1ui_1_1input__event_1ae103de91d2aa8f0330c1af4b3b7cfd57"></a>

### `key`

```cpp
std::uint32_t atlas::ui::input_event::key = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c421606d7e0399209a2a6d62659a60ff631a101/libs/ui/include/atlas/ui/input_session.hpp#L29)

Host-defined semantic identifier, not a native SDK type.

<a name="structatlas_1_1ui_1_1input__event_1a23016c52a85539894ecaefaa23497fb2"></a>

### `action`

```cpp
std::optional<input::action_event> atlas::ui::input_event::action {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c421606d7e0399209a2a6d62659a60ff631a101/libs/ui/include/atlas/ui/input_session.hpp#L30)

Present only for semantic action packets.

