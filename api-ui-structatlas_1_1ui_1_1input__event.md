# atlas::ui::input_event

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/68692d476ffb6746119abb870a60673f06bfaeed/libs/ui/include/atlas/ui/input_session.hpp#L33)

Value-only, replayable primary-pointer/key packet; no platform or device ownership.

## Public Attrib

<a name="structatlas_1_1ui_1_1input__event_1a9403eb21369b43508584e56942253659"></a>

### `kind`

```cpp
input_kind atlas::ui::input_event::kind = input_kind::pointer_move
```

[Source](https://github.com/ocarizr/atlas-ui/blob/68692d476ffb6746119abb870a60673f06bfaeed/libs/ui/include/atlas/ui/input_session.hpp#L35)

Validated before any batch callbacks.

<a name="structatlas_1_1ui_1_1input__event_1a2d44bfcecf4ad529cef0ba65214dccf6"></a>

### `position`

```cpp
layout_point atlas::ui::input_event::position {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/68692d476ffb6746119abb870a60673f06bfaeed/libs/ui/include/atlas/ui/input_session.hpp#L36)

Logical viewport coordinates; may lie outside the viewport.

<a name="structatlas_1_1ui_1_1input__event_1ae103de91d2aa8f0330c1af4b3b7cfd57"></a>

### `key`

```cpp
std::uint32_t atlas::ui::input_event::key = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/68692d476ffb6746119abb870a60673f06bfaeed/libs/ui/include/atlas/ui/input_session.hpp#L37)

Host-defined semantic identifier, not a native SDK type.

<a name="structatlas_1_1ui_1_1input__event_1a23016c52a85539894ecaefaa23497fb2"></a>

### `action`

```cpp
std::optional<input::action_event> atlas::ui::input_event::action {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/68692d476ffb6746119abb870a60673f06bfaeed/libs/ui/include/atlas/ui/input_session.hpp#L38)

Present only for semantic action packets.

<a name="structatlas_1_1ui_1_1input__event_1a7285ac4d1abb531ec0f54d179dbd19fe"></a>

### `scroll`

```cpp
layout_point atlas::ui::input_event::scroll {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/68692d476ffb6746119abb870a60673f06bfaeed/libs/ui/include/atlas/ui/input_session.hpp#L40)

Wheel notches; zero for other packets. One notch is 40 logical units.

