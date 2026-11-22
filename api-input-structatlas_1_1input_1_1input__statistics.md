# atlas::input::input_statistics

[Library index](library-input)

[Source](https://github.com/ocarizr/atlas-ui/blob/c056c15da6ff429c2c5440b9b7c175d3a123aa7f/libs/input/include/atlas/input/input_system.hpp#L114)

Observations of the most recently admitted dispatch.

## Public Attrib

<a name="structatlas_1_1input_1_1input__statistics_1ada81d18450d48a8e59a95a0aaf7b97d9"></a>

### `frame`

```cpp
std::uint64_t atlas::input::input_statistics::frame = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c056c15da6ff429c2c5440b9b7c175d3a123aa7f/libs/input/include/atlas/input/input_system.hpp#L116)

Last admitted dispatch.

<a name="structatlas_1_1input_1_1input__statistics_1a45a9b302410e2d73af27951ebe67d9c8"></a>

### `events`

```cpp
std::size_t atlas::input::input_statistics::events = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c056c15da6ff429c2c5440b9b7c175d3a123aa7f/libs/input/include/atlas/input/input_system.hpp#L117)

Processed normalized packets.

<a name="structatlas_1_1input_1_1input__statistics_1ac8953a9aaba666b1165b335b25163e90"></a>

### `callbacks`

```cpp
std::size_t atlas::input::input_statistics::callbacks = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c056c15da6ff429c2c5440b9b7c175d3a123aa7f/libs/input/include/atlas/input/input_system.hpp#L118)

Callback attempts in the last dispatch.

<a name="structatlas_1_1input_1_1input__statistics_1aa17713520f7d4fd00135c09b632ac446"></a>

### `failed`

```cpp
bool atlas::input::input_statistics::failed = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c056c15da6ff429c2c5440b9b7c175d3a123aa7f/libs/input/include/atlas/input/input_system.hpp#L119)

Dispatch requires explicit reset after callback/processor failure.

