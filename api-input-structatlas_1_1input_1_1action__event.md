# atlas::input::action_event

[Library index](library-input)

[Source](https://github.com/ocarizr/atlas-ui/blob/33a2874c1aac573795139727063a7b3e19b54667/libs/input/include/atlas/input/input_system.hpp#L33)

Independent of physical devices and UI elements.

## Public Attrib

<a name="structatlas_1_1input_1_1action__event_1a176f69fa160f18fddb4d9cb737670e2c"></a>

### `action`

```cpp
action_id atlas::input::action_event::action = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/33a2874c1aac573795139727063a7b3e19b54667/libs/input/include/atlas/input/input_system.hpp#L35)

Semantic action identity.

<a name="structatlas_1_1input_1_1action__event_1a91a7693265c3bcdeb3e858297847d979"></a>

### `type`

```cpp
value_type atlas::input::action_event::type = value_type::button
```

[Source](https://github.com/ocarizr/atlas-ui/blob/33a2874c1aac573795139727063a7b3e19b54667/libs/input/include/atlas/input/input_system.hpp#L36)

Value interpretation.

<a name="structatlas_1_1input_1_1action__event_1a6a7de33398db3a09c397702c17841405"></a>

### `phase`

```cpp
action_phase atlas::input::action_event::phase = action_phase::cancelled
```

[Source](https://github.com/ocarizr/atlas-ui/blob/33a2874c1aac573795139727063a7b3e19b54667/libs/input/include/atlas/input/input_system.hpp#L37)

Transition category.

<a name="structatlas_1_1input_1_1action__event_1ae9370f1f5f75b19176cd86b8f3d5a592"></a>

### `value`

```cpp
input_value atlas::input::action_event::value {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/33a2874c1aac573795139727063a7b3e19b54667/libs/input/include/atlas/input/input_system.hpp#L38)

Finite typed value; release/cancellation is neutral.

<a name="structatlas_1_1input_1_1action__event_1a441d4fa20d3c6dbf1c184d8dc5207ac2"></a>

### `frame`

```cpp
std::uint64_t atlas::input::action_event::frame = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/33a2874c1aac573795139727063a7b3e19b54667/libs/input/include/atlas/input/input_system.hpp#L39)

Owner-selected increasing dispatch identity.

