# atlas::ui::routed_event

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/ui/include/atlas/ui/input_session.hpp#L92)

Borrowed only for callback duration; copying this value is safe.

## Public Attrib

<a name="structatlas_1_1ui_1_1routed__event_1a2df76648ca3e53a78b46307da6941255"></a>

### `kind`

```cpp
event_kind atlas::ui::routed_event::kind
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/ui/include/atlas/ui/input_session.hpp#L94)

Semantic notification.

<a name="structatlas_1_1ui_1_1routed__event_1afb6842a014b3f64e1765bdb2007ab37d"></a>

### `phase`

```cpp
route_phase atlas::ui::routed_event::phase
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/ui/include/atlas/ui/input_session.hpp#L95)

Delivery stage.

<a name="structatlas_1_1ui_1_1routed__event_1ac8292ac17c1de56cdcb00babcdfc1a1d"></a>

### `target`

```cpp
element_handle atlas::ui::routed_event::target
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/ui/include/atlas/ui/input_session.hpp#L96)

Original destination, including generation/session.

<a name="structatlas_1_1ui_1_1routed__event_1a25af9da8a82391431f311a8be3497cba"></a>

### `current`

```cpp
element_handle atlas::ui::routed_event::current
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/ui/include/atlas/ui/input_session.hpp#L97)

Handler receiving this delivery.

<a name="structatlas_1_1ui_1_1routed__event_1a102b0859a26591f9a93b86c729b07489"></a>

### `position`

```cpp
layout_point atlas::ui::routed_event::position
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/ui/include/atlas/ui/input_session.hpp#L98)

Logical viewport coordinates.

<a name="structatlas_1_1ui_1_1routed__event_1ad0ed3b2371471028b0ffdbab2f916239"></a>

### `local`

```cpp
layout_point atlas::ui::routed_event::local
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/ui/include/atlas/ui/input_session.hpp#L99)

Inverse-transformed position relative to the original border.

<a name="structatlas_1_1ui_1_1routed__event_1ab20dd60f730c2a8b5c4e7223cb9d30b1"></a>

### `target_bounds`

```cpp
layout_rect atlas::ui::routed_event::target_bounds
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/ui/include/atlas/ui/input_session.hpp#L100)

Frozen viewport hull of the target for focus reveal.

<a name="structatlas_1_1ui_1_1routed__event_1a22c5fda38ff0b3e00f27eb06d7bc84ca"></a>

### `current_bounds`

```cpp
layout_rect atlas::ui::routed_event::current_bounds
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/ui/include/atlas/ui/input_session.hpp#L101)

Frozen viewport hull of the receiving element.

<a name="structatlas_1_1ui_1_1routed__event_1a7d86d7b74732afaa40834f750e4d937d"></a>

### `clip`

```cpp
layout_rect atlas::ui::routed_event::clip
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/ui/include/atlas/ui/input_session.hpp#L102)

Receiving element's intersected ancestor clip.

<a name="structatlas_1_1ui_1_1routed__event_1afe689f649f2fc17cc7ec99335bd6230a"></a>

### `key`

```cpp
std::uint32_t atlas::ui::routed_event::key = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/ui/include/atlas/ui/input_session.hpp#L103)

Semantic key identifier from the input packet.

<a name="structatlas_1_1ui_1_1routed__event_1aa6e680625a22933136425dd09cabd648"></a>

### `frame`

```cpp
std::uint64_t atlas::ui::routed_event::frame = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/ui/include/atlas/ui/input_session.hpp#L104)

Increasing owner-selected frame identity.

<a name="structatlas_1_1ui_1_1routed__event_1ab6a4a50e0dadfd8f2b9c2739d4691278"></a>

### `delta_seconds`

```cpp
float atlas::ui::routed_event::delta_seconds = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/ui/include/atlas/ui/input_session.hpp#L105)

Finite nonnegative frame delta.

<a name="structatlas_1_1ui_1_1routed__event_1aa7e069c5e564e86127a0e764ee37e962"></a>

### `target_alive`

```cpp
bool atlas::ui::routed_event::target_alive = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/ui/include/atlas/ui/input_session.hpp#L106)

Cleanup can refer to an already removed identity.

<a name="structatlas_1_1ui_1_1routed__event_1a3d3da5477e7e399476452d08316781ee"></a>

### `action`

```cpp
std::optional<input::action_event> atlas::ui::routed_event::action {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/ui/include/atlas/ui/input_session.hpp#L108)

Copied semantic payload, independent of devices.

<a name="structatlas_1_1ui_1_1routed__event_1a48ca6551f4d6085e61a3fd74eb09da20"></a>

### `scroll`

```cpp
layout_point atlas::ui::routed_event::scroll {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/ui/include/atlas/ui/input_session.hpp#L109)

Copied signed wheel notches.

<a name="structatlas_1_1ui_1_1routed__event_1a12b9e01079261053b2fea8b662ef064c"></a>

### `drag`

```cpp
std::optional<drag_event> atlas::ui::routed_event::drag {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/ui/include/atlas/ui/input_session.hpp#L110)

Owned drag metadata, present only on drag notifications.

