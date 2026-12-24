# atlas::renderer::recording_options

[Library index](library-renderer)

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/renderer/include/atlas/renderer/recording.hpp#L15)

Coarse scheduling policy selected from measured CPU recording cost.

## Public Attrib

<a name="structatlas_1_1renderer_1_1recording__options_1ae46b8f5e9c85f8cc32d745c09a57b57b"></a>

### `min_draws_per_batch`

```cpp
std::uint32_t atlas::renderer::recording_options::min_draws_per_batch = 4096
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/renderer/include/atlas/renderer/recording.hpp#L17)

Minimum average draws before adding a batch.

<a name="structatlas_1_1renderer_1_1recording__options_1aa1e3e626e47b84504574eab63780c5e2"></a>

### `max_batches`

```cpp
std::uint32_t atlas::renderer::recording_options::max_batches = 4
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/renderer/include/atlas/renderer/recording.hpp#L18)

Also limited by the renderer's capacity.

<a name="structatlas_1_1renderer_1_1recording__options_1ae8372604f605e2d550a39f3a38c00b40"></a>

### `allow_software_parallel`

```cpp
bool atlas::renderer::recording_options::allow_software_parallel =
false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/renderer/include/atlas/renderer/recording.hpp#L19)

Opt in after measuring software rasterizer CPU contention.

## Public Func

<a name="structatlas_1_1renderer_1_1recording__options_1ab99e20b6d961a52f945e9ad3205f8016"></a>

### `validate`

```cpp
void atlas::renderer::recording_options::validate() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/renderer/include/atlas/renderer/recording.hpp#L21)

Reject zero grain or unsupported concurrency limits.

