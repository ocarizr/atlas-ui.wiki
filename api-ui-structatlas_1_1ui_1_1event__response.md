# atlas::ui::event_response

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/ui/include/atlas/ui/input_session.hpp#L99)

Direct notifications ignore responses; ensure-visible honors only stop.

## Public Attrib

<a name="structatlas_1_1ui_1_1event__response_1a847119d20e9797ddec4c7a994531de0a"></a>

### `stop`

```cpp
bool atlas::ui::event_response::stop = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/ui/include/atlas/ui/input_session.hpp#L101)

Stop the current route after this handler.

<a name="structatlas_1_1ui_1_1event__response_1ac0ab5ef834b506d001072b3aa980ff90"></a>

### `capture_pointer`

```cpp
bool atlas::ui::event_response::capture_pointer = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/ui/include/atlas/ui/input_session.hpp#L102)

Capture to current on pointer-down only.

<a name="structatlas_1_1ui_1_1event__response_1a07b551c4406fba64ea3edd976e1e6294"></a>

### `release_pointer`

```cpp
bool atlas::ui::event_response::release_pointer = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/ui/include/atlas/ui/input_session.hpp#L103)

Release current capture from a pointer route.

<a name="structatlas_1_1ui_1_1event__response_1a50b10d08d5ce68fe39b5f0f237c32f7b"></a>

### `focus`

```cpp
bool atlas::ui::event_response::focus = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/ui/include/atlas/ui/input_session.hpp#L104)

Focus current if configured focusable.

<a name="structatlas_1_1ui_1_1event__response_1ac3096185c3d8fe98ec8a30206699f1a9"></a>

### `blur`

```cpp
bool atlas::ui::event_response::blur = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/ui/include/atlas/ui/input_session.hpp#L105)

Clear keyboard focus.

