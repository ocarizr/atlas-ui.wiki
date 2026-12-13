# atlas::renderer::recording_task

[Library index](library-renderer)

[Source](https://github.com/ocarizr/atlas-ui/blob/68692d476ffb6746119abb870a60673f06bfaeed/libs/renderer/include/atlas/renderer/recording.hpp#L43)

One exclusive operation, borrowed until the executor joins all accepted work.

## Public Func

<a name="classatlas_1_1renderer_1_1recording__task_1ac0d8f1501f80f6ea177326549bc66ce9"></a>

### `~recording_task`

```cpp
virtual atlas::renderer::recording_task::~recording_task()=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/68692d476ffb6746119abb870a60673f06bfaeed/libs/renderer/include/atlas/renderer/recording.hpp#L46)

Release only after every accepted task has joined.

<a name="classatlas_1_1renderer_1_1recording__task_1a7ce1ec855fc8ed4f7ce23b4a5e6affee"></a>

### `run`

```cpp
void atlas::renderer::recording_task::run()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/68692d476ffb6746119abb870a60673f06bfaeed/libs/renderer/include/atlas/renderer/recording.hpp#L47)

Run exactly once and publish failures for coordinator verification.

<a name="classatlas_1_1renderer_1_1recording__task_1a74b027b224cd3be5b299143e20ba9e90"></a>

### `verify`

```cpp
void atlas::renderer::recording_task::verify() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/68692d476ffb6746119abb870a60673f06bfaeed/libs/renderer/include/atlas/renderer/recording.hpp#L48)

Rethrow failure or reject an omitted task.

## Protected Func

<a name="classatlas_1_1renderer_1_1recording__task_1a1a9708a0671abba540bf1c44e361751c"></a>

### `record`

```cpp
virtual void atlas::renderer::recording_task::record()=0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/68692d476ffb6746119abb870a60673f06bfaeed/libs/renderer/include/atlas/renderer/recording.hpp#L50)

Record into this task's exclusive native context.

