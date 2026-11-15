# atlas::input::axis_modifier

[Library index](library-input)

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/input/include/atlas/input/processors.hpp#L31)

Map a scalar control into a weighted two-dimensional direction.

- [atlas::input::value_modifier](api-input-classatlas_1_1input_1_1value__modifier)

## Public Func

<a name="classatlas_1_1input_1_1axis__modifier_1adff393dc322eba352a7434ceda4f7eca"></a>

### `axis_modifier`

```cpp
atlas::input::axis_modifier::axis_modifier(input_value direction)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/input/include/atlas/input/processors.hpp#L34)

Map a scalar into a vector direction.

<a name="classatlas_1_1input_1_1axis__modifier_1a7d2a0b66c4393e08966e151136dd00aa"></a>

### `apply`

```cpp
input_value atlas::input::axis_modifier::apply(input_value value) const override
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/input/include/atlas/input/processors.hpp#L35)

Explicit scalar-to-vector composite.

