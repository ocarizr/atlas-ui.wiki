# atlas::input::input_trigger

[Library index](library-input)

[Source](https://github.com/ocarizr/atlas-ui/blob/2243c4173e59aa1598e50dea2fe660efa8147ddc/libs/input/include/atlas/input/processors.hpp#L85)

Immutable extension contract; per-action timing is owned by the input system.

## Public Func

<a name="classatlas_1_1input_1_1input__trigger_1a29cefb4b3908bc28e8cb3e29d012dc24"></a>

### `~input_trigger`

```cpp
virtual atlas::input::input_trigger::~input_trigger()=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2243c4173e59aa1598e50dea2fe660efa8147ddc/libs/input/include/atlas/input/processors.hpp#L88)

Shared immutable interaction rule.

<a name="classatlas_1_1input_1_1input__trigger_1ae25dc1a6bb963bf37627d992390598e4"></a>

### `evaluate`

```cpp
virtual trigger_decision atlas::input::input_trigger::evaluate(trigger_sample sample) const =0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2243c4173e59aa1598e50dea2fe660efa8147ddc/libs/input/include/atlas/input/processors.hpp#L90)

Evaluate without waiting or mutating shared interaction state.

Evaluate without sleeps, device polling or mutation of shared processor state.

