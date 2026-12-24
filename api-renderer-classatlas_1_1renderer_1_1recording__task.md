# atlas::renderer::recording_task

[Library index](library-renderer)

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/renderer/include/atlas/renderer/recording.hpp#L53)

One exclusive operation, borrowed until the executor joins all accepted work.

## Public Func

<a name="classatlas_1_1renderer_1_1recording__task_1ac0d8f1501f80f6ea177326549bc66ce9"></a>

### `~recording_task`

```cpp
virtual atlas::renderer::recording_task::~recording_task()=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/renderer/include/atlas/renderer/recording.hpp#L56)

Release only after every accepted task has joined.

<a name="classatlas_1_1renderer_1_1recording__task_1aba25a976c1b675305e5d4bc1e694cb3c"></a>

### `try_run`

```cpp
recording_result atlas::renderer::recording_task::try_run() noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/renderer/include/atlas/renderer/recording.hpp#L57)

Publish one terminal outcome.

<a name="classatlas_1_1renderer_1_1recording__task_1a7a14915e5c5bf4272de666da086ac4d2"></a>

### `outcome`

```cpp
recording_result atlas::renderer::recording_task::outcome() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/renderer/include/atlas/renderer/recording.hpp#L58)

Observe without waiting or retrying.

<a name="classatlas_1_1renderer_1_1recording__task_1a7ce1ec855fc8ed4f7ce23b4a5e6affee"></a>

### `run`

```cpp
void atlas::renderer::recording_task::run()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/renderer/include/atlas/renderer/recording.hpp#L59)

Run exactly once and publish failures for coordinator verification.

<a name="classatlas_1_1renderer_1_1recording__task_1a74b027b224cd3be5b299143e20ba9e90"></a>

### `verify`

```cpp
void atlas::renderer::recording_task::verify() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/renderer/include/atlas/renderer/recording.hpp#L60)

Rethrow failure or reject an omitted task.

## Protected Func

<a name="classatlas_1_1renderer_1_1recording__task_1a1a9708a0671abba540bf1c44e361751c"></a>

### `record`

```cpp
virtual void atlas::renderer::recording_task::record()=0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/renderer/include/atlas/renderer/recording.hpp#L62)

Record into this task's exclusive native context.

