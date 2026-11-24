# atlas::renderer::recording_statistics

[Library index](library-renderer)

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/renderer/include/atlas/renderer/recording.hpp#L24)

Observational result for the last successfully submitted frame.

## Public Attrib

<a name="structatlas_1_1renderer_1_1recording__statistics_1a57a253c9d5e2e1060448ad2bab5e52b7"></a>

### `command_lists`

```cpp
std::uint32_t atlas::renderer::recording_statistics::command_lists = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/renderer/include/atlas/renderer/recording.hpp#L26)

Lists submitted in stable frame order.

<a name="structatlas_1_1renderer_1_1recording__statistics_1a6f1003b3aa32afd3facd1fab9152a83b"></a>

### `worker_batches`

```cpp
std::uint32_t atlas::renderer::recording_statistics::worker_batches = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/renderer/include/atlas/renderer/recording.hpp#L27)

Batches handed to the borrowed executor.

<a name="structatlas_1_1renderer_1_1recording__statistics_1a2843e1a2ce3f41702ce2c40b809e8494"></a>

### `draws`

```cpp
std::uint64_t atlas::renderer::recording_statistics::draws = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/renderer/include/atlas/renderer/recording.hpp#L28)

Total validated draw packets.

