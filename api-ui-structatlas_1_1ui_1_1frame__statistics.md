# atlas::ui::frame_statistics

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/45f22a86b625458f8e464f73ae55a3c286e5540b/libs/ui/include/atlas/ui/frame_executor.hpp#L26)

Owner-thread observations; attempted phases include a failed phase.

## Public Attrib

<a name="structatlas_1_1ui_1_1frame__statistics_1a37e5205f41752f11a8c77849e5ef05d7"></a>

### `frame`

```cpp
std::uint64_t atlas::ui::frame_statistics::frame = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/45f22a86b625458f8e464f73ae55a3c286e5540b/libs/ui/include/atlas/ui/frame_executor.hpp#L28)

Current or most recently closed frame.

<a name="structatlas_1_1ui_1_1frame__statistics_1a220f22e8427f07f23f6ab8a8bfbcfb90"></a>

### `phases`

```cpp
std::uint32_t atlas::ui::frame_statistics::phases = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/45f22a86b625458f8e464f73ae55a3c286e5540b/libs/ui/include/atlas/ui/frame_executor.hpp#L29)

Names admitted in stable call order.

<a name="structatlas_1_1ui_1_1frame__statistics_1ada1b7bec793962503c5ddc18d1d38a33"></a>

### `parallel_phases`

```cpp
std::uint32_t atlas::ui::frame_statistics::parallel_phases = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/45f22a86b625458f8e464f73ae55a3c286e5540b/libs/ui/include/atlas/ui/frame_executor.hpp#L30)

Work phases attempting worker admission.

<a name="structatlas_1_1ui_1_1frame__statistics_1a7ef4b176b9893504a7d1cc41031cdc38"></a>

### `admitted_jobs`

```cpp
std::size_t atlas::ui::frame_statistics::admitted_jobs = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/45f22a86b625458f8e464f73ae55a3c286e5540b/libs/ui/include/atlas/ui/frame_executor.hpp#L31)

Actual accepted roots/children, including failed scopes.

<a name="structatlas_1_1ui_1_1frame__statistics_1a622a28c4baab99be8becfc834ab7b68d"></a>

### `failed`

```cpp
bool atlas::ui::frame_statistics::failed = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/45f22a86b625458f8e464f73ae55a3c286e5540b/libs/ui/include/atlas/ui/frame_executor.hpp#L32)

Later phases are forbidden until a newer frame begins.

<a name="structatlas_1_1ui_1_1frame__statistics_1a41b822032fc8c5851760db39e78f1009"></a>

### `closed`

```cpp
bool atlas::ui::frame_statistics::closed = true
```

[Source](https://github.com/ocarizr/atlas-ui/blob/45f22a86b625458f8e464f73ae55a3c286e5540b/libs/ui/include/atlas/ui/frame_executor.hpp#L33)

End-frame completed successfully, or no frame has begun.

