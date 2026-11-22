# atlas::input::scale_modifier

[Library index](library-input)

[Source](https://github.com/ocarizr/atlas-ui/blob/c056c15da6ff429c2c5440b9b7c175d3a123aa7f/libs/input/include/atlas/input/processors.hpp#L21)

Independent finite component scaling.

- [atlas::input::value_modifier](api-input-classatlas_1_1input_1_1value__modifier)

## Public Func

<a name="classatlas_1_1input_1_1scale__modifier_1ab4dd01752450be9c3ae3ef78bd42370c"></a>

### `scale_modifier`

```cpp
atlas::input::scale_modifier::scale_modifier(input_value factors)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c056c15da6ff429c2c5440b9b7c175d3a123aa7f/libs/input/include/atlas/input/processors.hpp#L24)

Finite per-component scale/swizzle weight.

<a name="classatlas_1_1input_1_1scale__modifier_1a4f29361c58343e703947a997db5af2e1"></a>

### `apply`

```cpp
input_value atlas::input::scale_modifier::apply(input_value value) const override
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c056c15da6ff429c2c5440b9b7c175d3a123aa7f/libs/input/include/atlas/input/processors.hpp#L25)

Scale both components with checks.

