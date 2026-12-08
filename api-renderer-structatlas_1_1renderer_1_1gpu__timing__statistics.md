# atlas::renderer::gpu_timing_statistics

[Library index](library-renderer)

[Source](https://github.com/ocarizr/atlas-ui/blob/164b50ed0ce944214cb80c35cf4772ad513522ba/libs/renderer/include/atlas/renderer/recording.hpp#L32)

Actual completed GPU intervals, separate from CPU recording and submission duration.

## Public Attrib

<a name="structatlas_1_1renderer_1_1gpu__timing__statistics_1a928eccec47795e35e9998cf4312b9482"></a>

### `completed_frames`

```cpp
std::uint64_t atlas::renderer::gpu_timing_statistics::completed_frames = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/164b50ed0ce944214cb80c35cf4772ad513522ba/libs/renderer/include/atlas/renderer/recording.hpp#L34)

Fence-completed measured pass submissions.

<a name="structatlas_1_1renderer_1_1gpu__timing__statistics_1a2becd4903998fb65639996d010a2021f"></a>

### `last_duration_us`

```cpp
double atlas::renderer::gpu_timing_statistics::last_duration_us = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/164b50ed0ce944214cb80c35cf4772ad513522ba/libs/renderer/include/atlas/renderer/recording.hpp#L35)

Latest completed GPU timestamp interval in microseconds.

<a name="structatlas_1_1renderer_1_1gpu__timing__statistics_1ab7a5d81194f38d5c2102d0e867b022de"></a>

### `completed_passes`

```cpp
std::uint64_t atlas::renderer::gpu_timing_statistics::completed_passes = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/164b50ed0ce944214cb80c35cf4772ad513522ba/libs/renderer/include/atlas/renderer/recording.hpp#L36)

Calibrated per-pass intervals exported successfully.

<a name="structatlas_1_1renderer_1_1gpu__timing__statistics_1ab3c926ef21675654224f1ec2604dd37d"></a>

### `dropped_intervals`

```cpp
std::uint64_t atlas::renderer::gpu_timing_statistics::dropped_intervals = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/164b50ed0ce944214cb80c35cf4772ad513522ba/libs/renderer/include/atlas/renderer/recording.hpp#L37)

Query, calibration, cancellation or capture losses.

<a name="structatlas_1_1renderer_1_1gpu__timing__statistics_1a64fa82a122b44d4fc0b6361e3155c0e1"></a>

### `calibration_failures`

```cpp
std::uint64_t atlas::renderer::gpu_timing_statistics::calibration_failures = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/164b50ed0ce944214cb80c35cf4772ad513522ba/libs/renderer/include/atlas/renderer/recording.hpp#L38)

Frames whose CPU alignment was rejected.

<a name="structatlas_1_1renderer_1_1gpu__timing__statistics_1af7a8bfd9a8e20ef9a0e7039775ba44fc"></a>

### `cancelled_frames`

```cpp
std::uint64_t atlas::renderer::gpu_timing_statistics::cancelled_frames = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/164b50ed0ce944214cb80c35cf4772ad513522ba/libs/renderer/include/atlas/renderer/recording.hpp#L39)

Instrumented frames abandoned before publication.

