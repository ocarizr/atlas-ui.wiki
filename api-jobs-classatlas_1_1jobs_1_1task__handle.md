# atlas::jobs::task_handle

[Library index](library-jobs)

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/jobs/include/atlas/jobs/task_handle.hpp#L53)

Retained direct-task result; owned input is cleaned before terminal publication.

An empty handle is invalid for observation. Coordinator waits rethrow stable failures and may pump origin-thread notifications; body cleanup precedes terminal publication. Copies retain the same result and admission reservation, including after runtime destruction. Waiting does not release that storage; other dependency/failure owners can retain it after the last user handle is dropped. Dropping a handle does not cancel accepted work.

## Friend

<a name="classatlas_1_1jobs_1_1task__handle_1acaf40e92f9f3fb4338eeaf7da238c8c3"></a>

### `detail::scheduler`

```cpp
friend struct detail::scheduler
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/jobs/include/atlas/jobs/task_handle.hpp#L87)



## Public Func

<a name="classatlas_1_1jobs_1_1task__handle_1a4d65eccbd67590d8a02bcb3f6c22b1c0"></a>

### `task_handle`

```cpp
atlas::jobs::task_handle::task_handle()=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/jobs/include/atlas/jobs/task_handle.hpp#L57)

Create an empty handle or retain a direct task's execution result.

<a name="classatlas_1_1jobs_1_1task__handle_1ae1d9e6e408aaf304ee5e4512d1d0dcb2"></a>

### `wait`

```cpp
void atlas::jobs::task_handle::wait() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/jobs/include/atlas/jobs/task_handle.hpp#L59)

Wait only from a coordinator, publish task effects and rethrow the recorded failure.

<a name="classatlas_1_1jobs_1_1task__handle_1a517d21ec7118d45007df49428b936bfc"></a>

### `wait_result`

```cpp
job_result atlas::jobs::task_handle::wait_result() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/jobs/include/atlas/jobs/task_handle.hpp#L62)

Pump coordinator notifications until completion and return the stable result. Empty handles report invalid_handle. Waiting from a worker or callback is a contract error.

<a name="classatlas_1_1jobs_1_1task__handle_1a970adac08fafc1dd372eaebd7ab50ea3"></a>

### `outcome`

```cpp
job_result atlas::jobs::task_handle::outcome() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/jobs/include/atlas/jobs/task_handle.hpp#L65)

Poll without blocking. Empty and unfinished handles report invalid_handle and not_ready.

<a name="classatlas_1_1jobs_1_1task__handle_1abaa73202cba17bd8581869e29854ed83"></a>

### `ready`

```cpp
bool atlas::jobs::task_handle::ready() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/jobs/include/atlas/jobs/task_handle.hpp#L67)

Report whether the task has published a terminal outcome without waiting.

<a name="classatlas_1_1jobs_1_1task__handle_1aec7295e3fba07a78bb28195c797a4571"></a>

### `status`

```cpp
job_status atlas::jobs::task_handle::status() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/jobs/include/atlas/jobs/task_handle.hpp#L69)

Read the current execution status; terminal status publishes immutable results.

<a name="classatlas_1_1jobs_1_1task__handle_1a4b04264a81afb90d1e6dc48c7084bff6"></a>

### `name`

```cpp
std::string_view atlas::jobs::task_handle::name() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/jobs/include/atlas/jobs/task_handle.hpp#L71)

Borrow the task's diagnostic label for as long as its handle remains alive.

<a name="classatlas_1_1jobs_1_1task__handle_1a3d99acc13b0a86ff2b17a41978305a37"></a>

### `exception`

```cpp
std::exception_ptr atlas::jobs::task_handle::exception() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/jobs/include/atlas/jobs/task_handle.hpp#L74)

Return the recorded original failure when available; observe completion before consuming results.

<a name="classatlas_1_1jobs_1_1task__handle_1ac1363529d95ac1ba04c74f4156aec302"></a>

### `timing`

```cpp
task_timing atlas::jobs::task_handle::timing() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/jobs/include/atlas/jobs/task_handle.hpp#L76)

Return terminal dependency, queue, execution, join and total durations.

<a name="classatlas_1_1jobs_1_1task__handle_1a56a9aaf9caf958430b6d163da7344517"></a>

### `id`

```cpp
std::uint64_t atlas::jobs::task_handle::id() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/jobs/include/atlas/jobs/task_handle.hpp#L78)

Return the runtime-local identity used to correlate direct-task diagnostics.

<a name="classatlas_1_1jobs_1_1task__handle_1aefc5fda19906c659003d8666becac50e"></a>

### `priority`

```cpp
job_priority atlas::jobs::task_handle::priority() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/jobs/include/atlas/jobs/task_handle.hpp#L80)

Read this task's effective scheduling class; categories do not set priority.

<a name="classatlas_1_1jobs_1_1task__handle_1ae4420b0918877eb56d941fc358045211"></a>

### `category`

```cpp
std::string_view atlas::jobs::task_handle::category() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/jobs/include/atlas/jobs/task_handle.hpp#L82)

Borrow the diagnostic category for as long as this handle retains the task.

<a name="classatlas_1_1jobs_1_1task__handle_1a533bf620feaf853b388f59ffe51c2996"></a>

### `scratch_usage`

```cpp
scratch_statistics atlas::jobs::task_handle::scratch_usage() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/jobs/include/atlas/jobs/task_handle.hpp#L84)

Read terminal scratch allocation statistics after scoped cleanup completes.

