# atlas::input::normalize_modifier

[Library index](library-input)

[Source](https://github.com/ocarizr/atlas-ui/blob/488765b5bb0ba2bbb5c7caa49f67e5300267b56e/libs/input/include/atlas/input/processors.hpp#L50)

Useful for composite keyboard directions and gamepad vectors.

- [atlas::input::value_modifier](api-input-classatlas_1_1input_1_1value__modifier)

## Public Func

<a name="classatlas_1_1input_1_1normalize__modifier_1ac50cfd91d169beec85adc66a1eef4b32"></a>

### `apply`

```cpp
input_value atlas::input::normalize_modifier::apply(input_value value) const override
```

[Source](https://github.com/ocarizr/atlas-ui/blob/488765b5bb0ba2bbb5c7caa49f67e5300267b56e/libs/input/include/atlas/input/processors.hpp#L53)

Limit magnitude to one, preserve zero.

