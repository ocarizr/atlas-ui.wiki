# atlas::jobs::job_context

[Library index](library-jobs)

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L338)

Executor-created capability: children join this job, including grandchildren. Context operations require the originating callback on its executing thread. Children share the runtime's record budget; submission can throw [job_capacity_exceeded](api-jobs-classatlas_1_1jobs_1_1job__capacity__exceeded) without waiting for capacity. An uncaught exception fails this scope after accepted children join.

## Friend

<a name="classatlas_1_1jobs_1_1job__context_1acaf40e92f9f3fb4338eeaf7da238c8c3"></a>

### `detail::scheduler`

```cpp
friend struct detail::scheduler
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L539)



<a name="classatlas_1_1jobs_1_1job__context_1a4e5e0ae01039383e61b35e58de6ce159"></a>

### `detail::range_access`

```cpp
friend struct detail::range_access
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L540)



## Public Func

<a name="classatlas_1_1jobs_1_1job__context_1ae984c2062ec61725fcf77a70e64d8f59"></a>

### `callbacks`

```cpp
completion_callbacks atlas::jobs::job_context::callbacks() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L342)

Return the origin-thread registration interface for completion notifications.

<a name="classatlas_1_1jobs_1_1job__context_1a5096e270abdb570c440fe0f9cc857564"></a>

### `stop_requested`

```cpp
bool atlas::jobs::job_context::stop_requested() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L345)

Inspect this scope's cooperative cancellation token without cancelling running code forcibly.

<a name="classatlas_1_1jobs_1_1job__context_1ae26135233fe3c8f670f4a268b9ce3155"></a>

### `throw_if_cancelled`

```cpp
void atlas::jobs::job_context::throw_if_cancelled() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L347)

Throw the cancellation cause when requested; prior writes are not rolled back.

<a name="classatlas_1_1jobs_1_1job__context_1a26e49c788dc956c0a1a5d290cb365ceb"></a>

### `priority`

```cpp
job_priority atlas::jobs::job_context::priority() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L349)

Read this task's effective scheduling class; categories do not set priority.

<a name="classatlas_1_1jobs_1_1job__context_1ab8a4c26576a3544fcf9cae7690fd8593"></a>

### `scratch`

```cpp
std::pmr::memory_resource & atlas::jobs::job_context::scratch() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L352)

Borrow the task-owned monotonic resource until scoped descendants and input cleanup finish.

<a name="classatlas_1_1jobs_1_1job__context_1aac0d2e95e6d23511673e41ed2602f8a4"></a>

### `access`

```cpp
access_guard atlas::jobs::job_context::access(std::span< const memory_access > regions) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L357)

Register declared memory regions atomically and retain the returned guard through the actual accesses.

- **regions**: Borrowed read/write descriptors declared before the actual accesses.

<a name="classatlas_1_1jobs_1_1job__context_1a374b56023012765e877f3cda4a43ea13"></a>

### `access`

```cpp
access_guard atlas::jobs::job_context::access(std::initializer_list< memory_access > regions) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L362)

Register declared memory regions atomically and retain the returned guard through the actual accesses.

- **regions**: Borrowed read/write descriptors declared before the actual accesses.

<a name="classatlas_1_1jobs_1_1job__context_1a297e5b912edecce523d45c996b3c4e0d"></a>

### `access`

```cpp
access_guard atlas::jobs::job_context::access(memory_access region) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L367)

Register declared memory regions atomically and retain the returned guard through the actual accesses.

- **region**: Borrowed read/write descriptor retained by the returned scope guard.

<a name="classatlas_1_1jobs_1_1job__context_1aea75b40b4ae0981d96bc95b2d38c8ff5"></a>

### `dispatcher`

```cpp
job_dispatcher atlas::jobs::job_context::dispatcher() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L370)

Return an independent default-policy client of the same pool; it does not attach new roots to this scope.

<a name="classatlas_1_1jobs_1_1job__context_1af229f4e7d96b7dadb45b256a112d9f80"></a>

### `continue_with`

```cpp
template <context_function Function>
task_handle atlas::jobs::job_context::continue_with(job_label label, Function function) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L378)

Dispatch an independent success-gated continuation after this task and its descendants finish.

- **label**: Owned diagnostic name and optional category for this work.

- **function**: Capture-free callback invoked with an executor-created context.

<a name="classatlas_1_1jobs_1_1job__context_1a9086c72d63d1d07ebac236ce8e58a46d"></a>

### `continue_with`

```cpp
template <typename Data, typename Function>
task_handle atlas::jobs::job_context::continue_with(job_label label, Data data, Function function) const
requires job_function<Function, Data>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L392)

Dispatch an independent success-gated continuation after this task and its descendants finish.

- **label**: Owned diagnostic name and optional category for this work.

- **data**: Input value retained by the newly submitted task and its attached descendants; borrowed targets must independently remain valid through that task completion.

- **function**: Capture-free callback invoked with an executor-created context.

<a name="classatlas_1_1jobs_1_1job__context_1a6c15da0ba102138c5f9dd55c3dad2411"></a>

### `spawn`

```cpp
template <context_function Function>
task_handle atlas::jobs::job_context::spawn(job_label label, Function function) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L403)

Attach a child to the currently executing scope; parent completion joins it before releasing input.

- **label**: Owned diagnostic name and optional category for this work.

- **function**: Capture-free callback invoked with an executor-created context.

<a name="classatlas_1_1jobs_1_1job__context_1a8aae63583542fe1024d3dbfe29cae9b4"></a>

### `after`

```cpp
template <context_function Function>
task_handle atlas::jobs::job_context::after(const task_handle &prerequisite, job_label label, Function function) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L415)

Attach a child gated by successful prerequisites; the current parent joins it. Failed prerequisites suppress the child body.

- **prerequisite**: Earlier task that must complete successfully before this body may run.

- **label**: Owned diagnostic name and optional category for this work.

- **function**: Capture-free callback invoked with an executor-created context.

<a name="classatlas_1_1jobs_1_1job__context_1a52395464437166e4fb158ed33a1637e2"></a>

### `after`

```cpp
template <context_function Function>
task_handle atlas::jobs::job_context::after(std::span< const task_handle > prerequisites, job_label label, Function function) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L427)

Attach a child gated by successful prerequisites; the current parent joins it. Failed prerequisites suppress the child body.

- **prerequisites**: Earlier tasks whose successful completion makes this body eligible.

- **label**: Owned diagnostic name and optional category for this work.

- **function**: Capture-free callback invoked with an executor-created context.

<a name="classatlas_1_1jobs_1_1job__context_1a6c6873efdbe3f7d0f6dda8f96e2d51fa"></a>

### `after`

```cpp
template <context_function Function>
task_handle atlas::jobs::job_context::after(std::initializer_list< task_handle > prerequisites, job_label label, Function function) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L440)

Attach a child gated by successful prerequisites; the current parent joins it. Failed prerequisites suppress the child body.

- **prerequisites**: Earlier tasks whose successful completion makes this body eligible.

- **label**: Owned diagnostic name and optional category for this work.

- **function**: Capture-free callback invoked with an executor-created context.

<a name="classatlas_1_1jobs_1_1job__context_1a5a377254546962b8d6cd8fef4dfd1217"></a>

### `spawn`

```cpp
template <typename Data, typename Function>
task_handle atlas::jobs::job_context::spawn(job_label label, Data data, Function function) const
requires job_function<Function, Data>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L456)

Attach a child to the currently executing scope; parent completion joins it before releasing input.

- **label**: Owned diagnostic name and optional category for this work.

- **data**: Input value retained by the newly submitted task and its attached descendants; borrowed targets must independently remain valid through that task completion.

- **function**: Capture-free callback invoked with an executor-created context.

<a name="classatlas_1_1jobs_1_1job__context_1a9b357e1f20e468255b535e4d42441cd5"></a>

### `after`

```cpp
template <typename Data, typename Function>
task_handle atlas::jobs::job_context::after(const task_handle &prerequisite, job_label label, Data data, Function function) const
requires job_function<Function, Data>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L471)

Attach a child gated by successful prerequisites; the current parent joins it. Failed prerequisites suppress the child body.

- **prerequisite**: Earlier task that must complete successfully before this body may run.

- **label**: Owned diagnostic name and optional category for this work.

- **data**: Input value retained by the newly submitted task and its attached descendants; borrowed targets must independently remain valid through that task completion.

- **function**: Capture-free callback invoked with an executor-created context.

<a name="classatlas_1_1jobs_1_1job__context_1a87bbe61b9e03f28bd5e60c8b91e33692"></a>

### `after`

```cpp
template <typename Data, typename Function>
task_handle atlas::jobs::job_context::after(std::span< const task_handle > prerequisites, job_label label, Data data, Function function) const
requires job_function<Function, Data>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L488)

Attach a child gated by successful prerequisites; the current parent joins it. Failed prerequisites suppress the child body.

- **prerequisites**: Earlier tasks whose successful completion makes this body eligible.

- **label**: Owned diagnostic name and optional category for this work.

- **data**: Input value retained by the newly submitted task and its attached descendants; borrowed targets must independently remain valid through that task completion.

- **function**: Capture-free callback invoked with an executor-created context.

<a name="classatlas_1_1jobs_1_1job__context_1aeea8d56bcdcb60879da60624e6823188"></a>

### `after`

```cpp
template <typename Data, typename Function>
task_handle atlas::jobs::job_context::after(std::initializer_list< task_handle > prerequisites, job_label label, Data data, Function function) const
requires job_function<Function, Data>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L505)

Attach a child gated by successful prerequisites; the current parent joins it. Failed prerequisites suppress the child body.

- **prerequisites**: Earlier tasks whose successful completion makes this body eligible.

- **label**: Owned diagnostic name and optional category for this work.

- **data**: Input value retained by the newly submitted task and its attached descendants; borrowed targets must independently remain valid through that task completion.

- **function**: Capture-free callback invoked with an executor-created context.

<a name="classatlas_1_1jobs_1_1job__context_1a9027f0f39f7167ebe082fe2618fe4262"></a>

### `parallel_for`

```cpp
template <typename T, typename Function>
task_handle atlas::jobs::job_context::parallel_for(job_label label, std::span< T > values, std::size_t grain, Function function) const
requires job_function<Function, std::span<T>>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L525)

Split a borrowed span into disjoint grains and return a handle joining every admitted chunk.

Scope rejection throws [job_capacity_exceeded](api-jobs-classatlas_1_1jobs_1_1job__capacity__exceeded) at submission. Later chunk rejection fails the returned scope with [job_error](api-jobs-namespaceatlas_1_1jobs#task__handle_8hpp_1a676116c9d6bfff5d27ce6a0801dbf70a) after accepted chunks join; partial writes remain.


- **label**: Owned diagnostic name and optional category for this work.

- **values**: Borrowed range; keep its elements alive until the returned handle joins all chunks.

- **grain**: Positive maximum elements per dispatched chunk.

- **function**: Capture-free callback invoked with an executor-created context.

<a name="classatlas_1_1jobs_1_1job__context_1af9bff118851152c1d414c94d408df9d3"></a>

### `parallel_for`

```cpp
template <typename T, typename Function>
task_handle atlas::jobs::job_context::parallel_for(job_label label, std::span< T > values, range_policy policy, Function function) const
requires job_function<Function, std::span<T>>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L535)

Attach a range scope using an explicit grain and execution policy.

Validate policy and attach a joining range scope to the executing parent.


- **label**: Owned diagnostic scope name.

- **values**: Borrowed input retained by the caller through all descendant joins.

- **policy**: Positive maximum callback size and explicit execution mode.

- **function**: Capture-free callback invoked on a worker with declared chunk access.

