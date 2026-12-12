# atlas::input::deadzone_modifier

[Library index](library-input)

[Source](https://github.com/ocarizr/atlas-ui/blob/c61f8e273a56b230da25ed691ba9447efa1357a2/libs/input/include/atlas/input/processors.hpp#L41)

Radial analog deadzone with normalized remainder.

- [atlas::input::value_modifier](api-input-classatlas_1_1input_1_1value__modifier)

## Public Func

<a name="classatlas_1_1input_1_1deadzone__modifier_1a0daa3ac7bdab0e8f6ed156a2b4b9514a"></a>

### `deadzone_modifier`

```cpp
atlas::input::deadzone_modifier::deadzone_modifier(float radius)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c61f8e273a56b230da25ed691ba9447efa1357a2/libs/input/include/atlas/input/processors.hpp#L44)

Finite radius in [0, 1).

<a name="classatlas_1_1input_1_1deadzone__modifier_1acaadc16ebaad684d509a8021415e25e3"></a>

### `apply`

```cpp
input_value atlas::input::deadzone_modifier::apply(input_value value) const override
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c61f8e273a56b230da25ed691ba9447efa1357a2/libs/input/include/atlas/input/processors.hpp#L45)

Radial zero/remap into the unit range.

