# atlas::renderer::recording_executor

[Library index](library-renderer)

[Source](https://github.com/ocarizr/atlas-ui/blob/5c07384a6b7cfe6d12b67ce0882121deaa98009b/libs/renderer/include/atlas/renderer/recording.hpp#L53)

Synchronous join boundary over an application's existing worker scheduler.

## Public Func

<a name="classatlas_1_1renderer_1_1recording__executor_1a687d4a3bf5902df4ae9b8ef12bb27266"></a>

### `~recording_executor`

```cpp
virtual atlas::renderer::recording_executor::~recording_executor()=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5c07384a6b7cfe6d12b67ce0882121deaa98009b/libs/renderer/include/atlas/renderer/recording.hpp#L56)

Owns no renderer or device.

<a name="classatlas_1_1renderer_1_1recording__executor_1ad9715d9f1c0fa19ac73d9abeea336c98"></a>

### `execute`

```cpp
virtual void atlas::renderer::recording_executor::execute(std::span< recording_task *const > tasks)=0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5c07384a6b7cfe6d12b67ce0882121deaa98009b/libs/renderer/include/atlas/renderer/recording.hpp#L57)

On success run each task once; always join accepted work before return or throw.

