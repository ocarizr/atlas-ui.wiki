# atlas::ui::event_response

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/ui/include/atlas/ui/input_session.hpp#L113)

Direct notifications ignore responses; ensure-visible honors only stop.

## Public Attrib

<a name="structatlas_1_1ui_1_1event__response_1a847119d20e9797ddec4c7a994531de0a"></a>

### `stop`

```cpp
bool atlas::ui::event_response::stop = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/ui/include/atlas/ui/input_session.hpp#L115)

Stop the current route after this handler.

<a name="structatlas_1_1ui_1_1event__response_1ac0ab5ef834b506d001072b3aa980ff90"></a>

### `capture_pointer`

```cpp
bool atlas::ui::event_response::capture_pointer = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/ui/include/atlas/ui/input_session.hpp#L116)

Capture to current on pointer-down only.

<a name="structatlas_1_1ui_1_1event__response_1a07b551c4406fba64ea3edd976e1e6294"></a>

### `release_pointer`

```cpp
bool atlas::ui::event_response::release_pointer = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/ui/include/atlas/ui/input_session.hpp#L117)

Release current capture from a pointer route.

<a name="structatlas_1_1ui_1_1event__response_1a50b10d08d5ce68fe39b5f0f237c32f7b"></a>

### `focus`

```cpp
bool atlas::ui::event_response::focus = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/ui/include/atlas/ui/input_session.hpp#L118)

Focus current if configured focusable.

<a name="structatlas_1_1ui_1_1event__response_1ac3096185c3d8fe98ec8a30206699f1a9"></a>

### `blur`

```cpp
bool atlas::ui::event_response::blur = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/ui/include/atlas/ui/input_session.hpp#L119)

Clear keyboard focus.

<a name="structatlas_1_1ui_1_1event__response_1ad09e240a79c5163b63663a0cc514b4d2"></a>

### `offer`

```cpp
drag_payload atlas::ui::event_response::offer {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/ui/include/atlas/ui/input_session.hpp#L120)

Optional replacement from drag_prepare only.

<a name="structatlas_1_1ui_1_1event__response_1acab4d9f1a3eeca34a2674ca556b0a1c7"></a>

### `acceptance`

```cpp
drag_acceptance atlas::ui::event_response::acceptance = drag_acceptance::defer
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/ui/include/atlas/ui/input_session.hpp#L121)

drag_query policy.

<a name="structatlas_1_1ui_1_1event__response_1ace551bec557b96cce0ffdef8c90d1a8f"></a>

### `operation`

```cpp
drag_operation atlas::ui::event_response::operation = drag_operation::none
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/ui/include/atlas/ui/input_session.hpp#L122)

Optional negotiated query choice.

