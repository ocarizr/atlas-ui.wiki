# atlas::input::event

[Library index](library-input)

[Source](https://github.com/ocarizr/atlas-ui/blob/488765b5bb0ba2bbb5c7caa49f67e5300267b56e/libs/input/include/atlas/input/events.hpp#L54)

Value-only event suitable for deterministic replay.

## Public Attrib

<a name="structatlas_1_1input_1_1event_1ab7f5040ba67e58ec556ecd622affda0c"></a>

### `kind`

```cpp
event_kind atlas::input::event::kind = event_kind::control_changed
```

[Source](https://github.com/ocarizr/atlas-ui/blob/488765b5bb0ba2bbb5c7caa49f67e5300267b56e/libs/input/include/atlas/input/events.hpp#L56)

Event category.

<a name="structatlas_1_1input_1_1event_1aeca6497907fb88023edc08e57acab26c"></a>

### `device`

```cpp
device_identity atlas::input::event::device {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/488765b5bb0ba2bbb5c7caa49f67e5300267b56e/libs/input/include/atlas/input/events.hpp#L57)

Valid nonzero identity for device events.

<a name="structatlas_1_1input_1_1event_1ac47732c3e01433de9d8897d7c87bc2e4"></a>

### `control`

```cpp
std::uint32_t atlas::input::event::control = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/488765b5bb0ba2bbb5c7caa49f67e5300267b56e/libs/input/include/atlas/input/events.hpp#L58)

Semantic control code; key enum values for keyboard.

<a name="structatlas_1_1input_1_1event_1a4ee5775f0c5434356e285f9503638dcc"></a>

### `value`

```cpp
input_value atlas::input::event::value {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/488765b5bb0ba2bbb5c7caa49f67e5300267b56e/libs/input/include/atlas/input/events.hpp#L59)

New value or pointer position.

<a name="structatlas_1_1input_1_1event_1a63a98b0a6e17d2b9f8f1e075e4e2d1f4"></a>

### `source`

```cpp
std::uint64_t atlas::input::event::source = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/488765b5bb0ba2bbb5c7caa49f67e5300267b56e/libs/input/include/atlas/input/events.hpp#L60)

Zero is global/synthetic; queues assign a unique source.

<a name="structatlas_1_1input_1_1event_1a25eb277c514d63bc28dca79d562503d3"></a>

### `position`

```cpp
input_value atlas::input::event::position {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/488765b5bb0ba2bbb5c7caa49f67e5300267b56e/libs/input/include/atlas/input/events.hpp#L61)

Optional physical pointer location accompanying a button sample.

