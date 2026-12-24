# atlas::renderer::resource_limits

[Library index](library-renderer)

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/renderer/include/atlas/renderer/resources.hpp#L100)

Hard admission limits include retired allocations and in-flight transfer staging.

## Public Attrib

<a name="structatlas_1_1renderer_1_1resource__limits_1afebfdc396e44d67e68db35b1cf5415fc"></a>

### `max_resources`

```cpp
std::uint32_t atlas::renderer::resource_limits::max_resources = 256
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/renderer/include/atlas/renderer/resources.hpp#L102)

Shared buffer/texture slots.

<a name="structatlas_1_1renderer_1_1resource__limits_1ad84145d51e64402179ad8aabaa94841d"></a>

### `max_descriptors`

```cpp
std::uint32_t atlas::renderer::resource_limits::max_descriptors = 256
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/renderer/include/atlas/renderer/resources.hpp#L103)

Shader-visible texture SRV slots.

<a name="structatlas_1_1renderer_1_1resource__limits_1a0b0dc2e8c542995ef442eee3b7505d4f"></a>

### `max_transfers`

```cpp
std::uint32_t atlas::renderer::resource_limits::max_transfers = 8
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/renderer/include/atlas/renderer/resources.hpp#L104)

Pending copy/transition command batches.

<a name="structatlas_1_1renderer_1_1resource__limits_1a2e513da2c79e972c010050c08624a770"></a>

### `max_allocation_bytes`

```cpp
std::uint64_t atlas::renderer::resource_limits::max_allocation_bytes =
256ULL * 1024 * 1024
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/renderer/include/atlas/renderer/resources.hpp#L105)

Sum of aligned resource allocation requirements.

<a name="structatlas_1_1renderer_1_1resource__limits_1aa782c8cdf5530d76638f0abfebd2c80b"></a>

### `max_staging_bytes`

```cpp
std::uint64_t atlas::renderer::resource_limits::max_staging_bytes =
16ULL * 1024 * 1024
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/renderer/include/atlas/renderer/resources.hpp#L107)

Retained upload ring capacity, including placement padding.

## Public Func

<a name="structatlas_1_1renderer_1_1resource__limits_1acf09a24c22cbcebccdce8ce3ba100006"></a>

### `validate`

```cpp
void atlas::renderer::resource_limits::validate() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/renderer/include/atlas/renderer/resources.hpp#L109)

Reject empty capacities and unrepresentable configurations.

