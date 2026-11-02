# atlas::renderer::pass_limits

[Library index](library-renderer)

[Source](https://github.com/ocarizr/atlas-ui/blob/5ba645485664e684020dda0763d04c1838bc7843/libs/renderer/include/atlas/renderer/passes.hpp#L139)

Hard limits include retired pipelines and in-flight command batches.

## Public Attrib

<a name="structatlas_1_1renderer_1_1pass__limits_1ad1a0b7c21fd9717a2a4f3f44061789c1"></a>

### `max_pipelines`

```cpp
std::uint32_t atlas::renderer::pass_limits::max_pipelines = 64
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5ba645485664e684020dda0763d04c1838bc7843/libs/renderer/include/atlas/renderer/passes.hpp#L141)

Pipeline slots.

<a name="structatlas_1_1renderer_1_1pass__limits_1af159576bfc97b7e14374e9b1820cc5dd"></a>

### `max_passes`

```cpp
std::uint32_t atlas::renderer::pass_limits::max_passes = 32
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5ba645485664e684020dda0763d04c1838bc7843/libs/renderer/include/atlas/renderer/passes.hpp#L142)

Passes per submission.

<a name="structatlas_1_1renderer_1_1pass__limits_1a8e3dd9ff1efea64e6d12e211f710e934"></a>

### `max_draws`

```cpp
std::uint32_t atlas::renderer::pass_limits::max_draws = 4096
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5ba645485664e684020dda0763d04c1838bc7843/libs/renderer/include/atlas/renderer/passes.hpp#L143)

Draws across one submission.

<a name="structatlas_1_1renderer_1_1pass__limits_1abc602a3dbbe302ff1abacc7d191adee4"></a>

### `max_frames`

```cpp
std::uint32_t atlas::renderer::pass_limits::max_frames = 3
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5ba645485664e684020dda0763d04c1838bc7843/libs/renderer/include/atlas/renderer/passes.hpp#L144)

In-flight submissions, with nonblocking admission.

## Public Func

<a name="structatlas_1_1renderer_1_1pass__limits_1a1ec102ed08d4c48b3f5bf535d076131c"></a>

### `validate`

```cpp
void atlas::renderer::pass_limits::validate() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5ba645485664e684020dda0763d04c1838bc7843/libs/renderer/include/atlas/renderer/passes.hpp#L145)

Reject unbounded or empty capacities.

