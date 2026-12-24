# atlas::renderer::recording_executor

[Library index](library-renderer)

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/renderer/include/atlas/renderer/recording.hpp#L78)

Synchronous join boundary over an application's existing worker scheduler.

## Public Func

<a name="classatlas_1_1renderer_1_1recording__executor_1a687d4a3bf5902df4ae9b8ef12bb27266"></a>

### `~recording_executor`

```cpp
virtual atlas::renderer::recording_executor::~recording_executor()=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/renderer/include/atlas/renderer/recording.hpp#L81)

Owns no renderer or device.

<a name="classatlas_1_1renderer_1_1recording__executor_1ad9715d9f1c0fa19ac73d9abeea336c98"></a>

### `execute`

```cpp
virtual void atlas::renderer::recording_executor::execute(std::span< recording_task *const > tasks)=0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/renderer/include/atlas/renderer/recording.hpp#L82)

On success run each task once; always join accepted work before return or throw.

