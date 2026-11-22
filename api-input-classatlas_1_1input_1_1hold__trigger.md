# atlas::input::hold_trigger

[Library index](library-input)

[Source](https://github.com/ocarizr/atlas-ui/blob/c056c15da6ff429c2c5440b9b7c175d3a123aa7f/libs/input/include/atlas/input/processors.hpp#L95)

Perform after continuous actuation for the configured duration.

- [atlas::input::input_trigger](api-input-classatlas_1_1input_1_1input__trigger)

## Public Func

<a name="classatlas_1_1input_1_1hold__trigger_1a521d53a422a7a09c5897db7d62ef3d86"></a>

### `hold_trigger`

```cpp
atlas::input::hold_trigger::hold_trigger(double seconds)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c056c15da6ff429c2c5440b9b7c175d3a123aa7f/libs/input/include/atlas/input/processors.hpp#L98)

Finite positive recognition duration.

<a name="classatlas_1_1input_1_1hold__trigger_1a9a9fa5674fcb8dbb97be14c4a44ca5d8"></a>

### `evaluate`

```cpp
trigger_decision atlas::input::hold_trigger::evaluate(trigger_sample sample) const override
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c056c15da6ff429c2c5440b9b7c175d3a123aa7f/libs/input/include/atlas/input/processors.hpp#L99)

Perform at the threshold.

