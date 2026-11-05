# atlas::renderer::pass_limits

[Library index](library-renderer)

[Source](https://github.com/ocarizr/atlas-ui/blob/705d0ff18f8ed5ff99fb770d507510fe9c8ee683/libs/renderer/include/atlas/renderer/passes.hpp#L140)

Hard limits include retired pipelines and in-flight command batches.

## Public Attrib

<a name="structatlas_1_1renderer_1_1pass__limits_1ad1a0b7c21fd9717a2a4f3f44061789c1"></a>

### `max_pipelines`

```cpp
std::uint32_t atlas::renderer::pass_limits::max_pipelines = 64
```

[Source](https://github.com/ocarizr/atlas-ui/blob/705d0ff18f8ed5ff99fb770d507510fe9c8ee683/libs/renderer/include/atlas/renderer/passes.hpp#L142)

Pipeline slots.

<a name="structatlas_1_1renderer_1_1pass__limits_1af159576bfc97b7e14374e9b1820cc5dd"></a>

### `max_passes`

```cpp
std::uint32_t atlas::renderer::pass_limits::max_passes = 32
```

[Source](https://github.com/ocarizr/atlas-ui/blob/705d0ff18f8ed5ff99fb770d507510fe9c8ee683/libs/renderer/include/atlas/renderer/passes.hpp#L143)

Passes per submission.

<a name="structatlas_1_1renderer_1_1pass__limits_1a8e3dd9ff1efea64e6d12e211f710e934"></a>

### `max_draws`

```cpp
std::uint32_t atlas::renderer::pass_limits::max_draws = 4096
```

[Source](https://github.com/ocarizr/atlas-ui/blob/705d0ff18f8ed5ff99fb770d507510fe9c8ee683/libs/renderer/include/atlas/renderer/passes.hpp#L144)

Draws across one submission.

<a name="structatlas_1_1renderer_1_1pass__limits_1abc602a3dbbe302ff1abacc7d191adee4"></a>

### `max_frames`

```cpp
std::uint32_t atlas::renderer::pass_limits::max_frames = 3
```

[Source](https://github.com/ocarizr/atlas-ui/blob/705d0ff18f8ed5ff99fb770d507510fe9c8ee683/libs/renderer/include/atlas/renderer/passes.hpp#L145)

In-flight submissions, with nonblocking admission.

<a name="structatlas_1_1renderer_1_1pass__limits_1acc233dcc94ed253a793c8867581ff37a"></a>

### `max_recording_batches`

```cpp
std::uint32_t atlas::renderer::pass_limits::max_recording_batches = 8
```

[Source](https://github.com/ocarizr/atlas-ui/blob/705d0ff18f8ed5ff99fb770d507510fe9c8ee683/libs/renderer/include/atlas/renderer/passes.hpp#L146)

Exclusive contexts per in-flight frame.

## Public Func

<a name="structatlas_1_1renderer_1_1pass__limits_1a1ec102ed08d4c48b3f5bf535d076131c"></a>

### `validate`

```cpp
void atlas::renderer::pass_limits::validate() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/705d0ff18f8ed5ff99fb770d507510fe9c8ee683/libs/renderer/include/atlas/renderer/passes.hpp#L147)

Reject unbounded or empty capacities.

