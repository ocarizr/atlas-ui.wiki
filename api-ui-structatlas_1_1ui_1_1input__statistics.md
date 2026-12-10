# atlas::ui::input_statistics

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/9ec831dc7a65bc0aa1492f55eb171f81f09bec89/libs/ui/include/atlas/ui/input_session.hpp#L153)

Last admitted frame and callback attempts, excluding arbitrary handler allocations.

## Public Attrib

<a name="structatlas_1_1ui_1_1input__statistics_1a4771976faf4b86054c154db9fcabc3a8"></a>

### `frame`

```cpp
std::uint64_t atlas::ui::input_statistics::frame = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9ec831dc7a65bc0aa1492f55eb171f81f09bec89/libs/ui/include/atlas/ui/input_session.hpp#L155)

Last admitted frame.

<a name="structatlas_1_1ui_1_1input__statistics_1a13a8f9932412e9bed77d523cb8e899d9"></a>

### `events`

```cpp
std::size_t atlas::ui::input_statistics::events = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9ec831dc7a65bc0aa1492f55eb171f81f09bec89/libs/ui/include/atlas/ui/input_session.hpp#L156)

Input packets consumed in order.

<a name="structatlas_1_1ui_1_1input__statistics_1a510b84f1f07615184f1d695481538e8f"></a>

### `callbacks`

```cpp
std::size_t atlas::ui::input_statistics::callbacks = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9ec831dc7a65bc0aa1492f55eb171f81f09bec89/libs/ui/include/atlas/ui/input_session.hpp#L157)

Callback attempts, including one that throws.

<a name="structatlas_1_1ui_1_1input__statistics_1a560cbc5cab25d5f0f1396e8c28296407"></a>

### `closed`

```cpp
bool atlas::ui::input_statistics::closed = true
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9ec831dc7a65bc0aa1492f55eb171f81f09bec89/libs/ui/include/atlas/ui/input_session.hpp#L158)

End-frame or shutdown completed.

<a name="structatlas_1_1ui_1_1input__statistics_1a9480f777a823b3466ee83f045b8b3b64"></a>

### `failed`

```cpp
bool atlas::ui::input_statistics::failed = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9ec831dc7a65bc0aa1492f55eb171f81f09bec89/libs/ui/include/atlas/ui/input_session.hpp#L159)

Further dispatch waits for a newer begin-frame or shutdown.

<a name="structatlas_1_1ui_1_1input__statistics_1a072a0c14322060daf86ada1ecce7da8e"></a>

### `navigation_candidates`

```cpp
std::size_t atlas::ui::input_statistics::navigation_candidates = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9ec831dc7a65bc0aa1492f55eb171f81f09bec89/libs/ui/include/atlas/ui/input_session.hpp#L160)

Cumulative visits across this frame.

