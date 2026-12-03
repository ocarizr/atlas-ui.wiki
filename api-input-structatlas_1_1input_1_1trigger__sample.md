# atlas::input::trigger_sample

[Library index](library-input)

[Source](https://github.com/ocarizr/atlas-ui/blob/450d6106a2294cef741ac75336838cf15ebc423e/libs/input/include/atlas/input/processors.hpp#L69)

Stateful timing belongs to the action, not a shared trigger instance.

## Public Attrib

<a name="structatlas_1_1input_1_1trigger__sample_1a2c8bd824e99f097c06408a2cd99c99a9"></a>

### `elapsed`

```cpp
double atlas::input::trigger_sample::elapsed = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/450d6106a2294cef741ac75336838cf15ebc423e/libs/input/include/atlas/input/processors.hpp#L71)

Caller-clock seconds since actuation.

<a name="structatlas_1_1input_1_1trigger__sample_1afca25b54f238099afaa532fe10971ce0"></a>

### `released`

```cpp
bool atlas::input::trigger_sample::released = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/450d6106a2294cef741ac75336838cf15ebc423e/libs/input/include/atlas/input/processors.hpp#L72)

The action just became neutral.

<a name="structatlas_1_1input_1_1trigger__sample_1a83e1ede181d483f74c6c2670f40d9ce1"></a>

### `performed`

```cpp
bool atlas::input::trigger_sample::performed = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/450d6106a2294cef741ac75336838cf15ebc423e/libs/input/include/atlas/input/processors.hpp#L73)

Already performed in the current actuation.

