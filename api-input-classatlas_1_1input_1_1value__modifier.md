# atlas::input::value_modifier

[Library index](library-input)

[Source](https://github.com/ocarizr/atlas-ui/blob/c4142edda8f29505f116ab2d2948daf3cb31f4c0/libs/input/include/atlas/input/processors.hpp#L12)

Consumers can extend processing without changing binding dispatch.

## Public Func

<a name="classatlas_1_1input_1_1value__modifier_1a8697e1f00eabbc99cd31ede3a5d800f8"></a>

### `~value_modifier`

```cpp
virtual atlas::input::value_modifier::~value_modifier()=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4142edda8f29505f116ab2d2948daf3cb31f4c0/libs/input/include/atlas/input/processors.hpp#L15)

Shared immutable processor ownership.

<a name="classatlas_1_1input_1_1value__modifier_1a07c17f0f041114616141895da19cb7d0"></a>

### `apply`

```cpp
virtual input_value atlas::input::value_modifier::apply(input_value value) const =0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4142edda8f29505f116ab2d2948daf3cb31f4c0/libs/input/include/atlas/input/processors.hpp#L17)

Fast finite transformation; no waits.

