# atlas::input::tap_trigger

[Library index](library-input)

[Source](https://github.com/ocarizr/atlas-ui/blob/b00c40962e316e05a95eb31c4e7722f73e1edb50/libs/input/include/atlas/input/processors.hpp#L104)

A null action trigger implements ordinary press/value behavior.

- [atlas::input::input_trigger](api-input-classatlas_1_1input_1_1input__trigger)

## Public Func

<a name="classatlas_1_1input_1_1tap__trigger_1a27d90f68bf482735c1cd945644915649"></a>

### `tap_trigger`

```cpp
atlas::input::tap_trigger::tap_trigger(double seconds)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b00c40962e316e05a95eb31c4e7722f73e1edb50/libs/input/include/atlas/input/processors.hpp#L107)

Finite positive maximum tap duration.

<a name="classatlas_1_1input_1_1tap__trigger_1a945022fb72c4776f043aacae5cc5e372"></a>

### `evaluate`

```cpp
trigger_decision atlas::input::tap_trigger::evaluate(trigger_sample sample) const override
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b00c40962e316e05a95eb31c4e7722f73e1edb50/libs/input/include/atlas/input/processors.hpp#L108)

Perform on timely release.

