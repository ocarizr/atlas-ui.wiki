# atlas::renderer::gpu_timing_statistics

[Library index](library-renderer)

[Source](https://github.com/ocarizr/atlas-ui/blob/04f54e94794f83d9316894f866ff911998a126c1/libs/renderer/include/atlas/renderer/recording.hpp#L32)

Actual completed GPU intervals, separate from CPU recording and submission duration.

## Public Attrib

<a name="structatlas_1_1renderer_1_1gpu__timing__statistics_1a928eccec47795e35e9998cf4312b9482"></a>

### `completed_frames`

```cpp
std::uint64_t atlas::renderer::gpu_timing_statistics::completed_frames = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/04f54e94794f83d9316894f866ff911998a126c1/libs/renderer/include/atlas/renderer/recording.hpp#L34)

Fence-completed measured pass submissions.

<a name="structatlas_1_1renderer_1_1gpu__timing__statistics_1a2becd4903998fb65639996d010a2021f"></a>

### `last_duration_us`

```cpp
double atlas::renderer::gpu_timing_statistics::last_duration_us = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/04f54e94794f83d9316894f866ff911998a126c1/libs/renderer/include/atlas/renderer/recording.hpp#L35)

Latest completed GPU timestamp interval in microseconds.

