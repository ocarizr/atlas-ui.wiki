# atlas::jobs::job_dispatcher

[Library index](library-jobs)

[Source](https://github.com/ocarizr/atlas-ui/blob/9c421606d7e0399209a2a6d62659a60ff631a101/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L109)

A non-owning client of the application's one worker pool. Obtain by injection.

## Public Func

<a name="classatlas_1_1jobs_1_1job__dispatcher_1acf113f7166238f07c6e643637ed3d018"></a>

### `callbacks`

```cpp
completion_callbacks atlas::jobs::job_dispatcher::callbacks() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c421606d7e0399209a2a6d62659a60ff631a101/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L113)

Return the origin-thread registration interface for completion notifications.

<a name="classatlas_1_1jobs_1_1job__dispatcher_1ab2d9c62b1125986a82187e77cde409cf"></a>

### `with_options`

```cpp
job_dispatcher atlas::jobs::job_dispatcher::with_options(job_options options) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c421606d7e0399209a2a6d62659a60ff631a101/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L118)

Create a non-owning dispatch view with explicit priority and cooperative cancellation policy.

- **options**: Explicit validated configuration/policy for this instance.

<a name="classatlas_1_1jobs_1_1job__dispatcher_1a190d48a38312a38013ae920bf40cc9af"></a>

### `run`

```cpp
template <context_function Function>
task_handle atlas::jobs::job_dispatcher::run(job_label label, Function function) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c421606d7e0399209a2a6d62659a60ff631a101/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L125)

Dispatch an independent root on the shared worker pool; it does not inherit a caller's child lifetime.

- **label**: Owned diagnostic name and optional category for this work.

- **function**: Capture-free callback invoked with an executor-created context.

<a name="classatlas_1_1jobs_1_1job__dispatcher_1a065f7c73cdbd0ec7ba9c02be4f52a028"></a>

### `after`

```cpp
template <context_function Function>
task_handle atlas::jobs::job_dispatcher::after(const task_handle &prerequisite, job_label label, Function function) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c421606d7e0399209a2a6d62659a60ff631a101/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L137)

Dispatch work only after every prerequisite succeeds; failed prerequisites suppress its body.

- **prerequisite**: Earlier task that must complete successfully before this body may run.

- **label**: Owned diagnostic name and optional category for this work.

- **function**: Capture-free callback invoked with an executor-created context.

<a name="classatlas_1_1jobs_1_1job__dispatcher_1aa690dd017febb614a1ff6ba7a6e74a57"></a>

### `after`

```cpp
template <context_function Function>
task_handle atlas::jobs::job_dispatcher::after(std::span< const task_handle > prerequisites, job_label label, Function function) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c421606d7e0399209a2a6d62659a60ff631a101/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L149)

Dispatch work only after every prerequisite succeeds; failed prerequisites suppress its body.

- **prerequisites**: Earlier tasks whose successful completion makes this body eligible.

- **label**: Owned diagnostic name and optional category for this work.

- **function**: Capture-free callback invoked with an executor-created context.

<a name="classatlas_1_1jobs_1_1job__dispatcher_1af59c870940b9291c41115d71f1e31642"></a>

### `after`

```cpp
template <context_function Function>
task_handle atlas::jobs::job_dispatcher::after(std::initializer_list< task_handle > prerequisites, job_label label, Function function) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c421606d7e0399209a2a6d62659a60ff631a101/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L162)

Dispatch work only after every prerequisite succeeds; failed prerequisites suppress its body.

- **prerequisites**: Earlier tasks whose successful completion makes this body eligible.

- **label**: Owned diagnostic name and optional category for this work.

- **function**: Capture-free callback invoked with an executor-created context.

<a name="classatlas_1_1jobs_1_1job__dispatcher_1a2bcfe371b6f2ad31a2220fe7e8ca4007"></a>

### `run`

```cpp
template <typename Data, typename Function>
task_handle atlas::jobs::job_dispatcher::run(job_label label, Data data, Function function) const
requires job_function<Function, Data>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c421606d7e0399209a2a6d62659a60ff631a101/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L178)

Dispatch an independent root on the shared worker pool; it does not inherit a caller's child lifetime.

- **label**: Owned diagnostic name and optional category for this work.

- **data**: Input value retained by the newly submitted task and its attached descendants; borrowed targets must independently remain valid through that task completion.

- **function**: Capture-free callback invoked with an executor-created context.

<a name="classatlas_1_1jobs_1_1job__dispatcher_1a90e457cd1035796ec340dcbf5243157f"></a>

### `after`

```cpp
template <typename Data, typename Function>
task_handle atlas::jobs::job_dispatcher::after(const task_handle &prerequisite, job_label label, Data data, Function function) const
requires job_function<Function, Data>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c421606d7e0399209a2a6d62659a60ff631a101/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L193)

Dispatch work only after every prerequisite succeeds; failed prerequisites suppress its body.

- **prerequisite**: Earlier task that must complete successfully before this body may run.

- **label**: Owned diagnostic name and optional category for this work.

- **data**: Input value retained by the newly submitted task and its attached descendants; borrowed targets must independently remain valid through that task completion.

- **function**: Capture-free callback invoked with an executor-created context.

<a name="classatlas_1_1jobs_1_1job__dispatcher_1a374c7f9aaf5880b8ccc999e75f7d79b1"></a>

### `after`

```cpp
template <typename Data, typename Function>
task_handle atlas::jobs::job_dispatcher::after(std::span< const task_handle > prerequisites, job_label label, Data data, Function function) const
requires job_function<Function, Data>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c421606d7e0399209a2a6d62659a60ff631a101/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L210)

Dispatch work only after every prerequisite succeeds; failed prerequisites suppress its body.

- **prerequisites**: Earlier tasks whose successful completion makes this body eligible.

- **label**: Owned diagnostic name and optional category for this work.

- **data**: Input value retained by the newly submitted task and its attached descendants; borrowed targets must independently remain valid through that task completion.

- **function**: Capture-free callback invoked with an executor-created context.

<a name="classatlas_1_1jobs_1_1job__dispatcher_1a54b413e970ee04889ac4a9f3aa2a48a7"></a>

### `after`

```cpp
template <typename Data, typename Function>
task_handle atlas::jobs::job_dispatcher::after(std::initializer_list< task_handle > prerequisites, job_label label, Data data, Function function) const
requires job_function<Function, Data>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c421606d7e0399209a2a6d62659a60ff631a101/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L227)

Dispatch work only after every prerequisite succeeds; failed prerequisites suppress its body.

- **prerequisites**: Earlier tasks whose successful completion makes this body eligible.

- **label**: Owned diagnostic name and optional category for this work.

- **data**: Input value retained by the newly submitted task and its attached descendants; borrowed targets must independently remain valid through that task completion.

- **function**: Capture-free callback invoked with an executor-created context.

<a name="classatlas_1_1jobs_1_1job__dispatcher_1a87736dea1b636e8698332d392560d544"></a>

### `fence`

```cpp
task_handle atlas::jobs::job_dispatcher::fence(job_label label, std::span< const task_handle > prerequisites) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c421606d7e0399209a2a6d62659a60ff631a101/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L238)

Create a named fan-in task that completes after its prerequisites succeed.

- **label**: Owned diagnostic name and optional category for this work.

- **prerequisites**: Earlier tasks whose successful completion makes this body eligible.

<a name="classatlas_1_1jobs_1_1job__dispatcher_1a1fe4a63029803a8db58036f433ecafd4"></a>

### `fence`

```cpp
task_handle atlas::jobs::job_dispatcher::fence(job_label label, std::initializer_list< task_handle > prerequisites) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c421606d7e0399209a2a6d62659a60ff631a101/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L243)

Create a named fan-in task that completes after its prerequisites succeed.

- **label**: Owned diagnostic name and optional category for this work.

- **prerequisites**: Earlier tasks whose successful completion makes this body eligible.

<a name="classatlas_1_1jobs_1_1job__dispatcher_1a5bffd3f9c71709e7f3237735da17b318"></a>

### `parallel_for`

```cpp
template <typename T, typename Function>
task_handle atlas::jobs::job_dispatcher::parallel_for(job_label label, std::span< T > values, std::size_t grain, Function function) const
requires job_function<Function, std::span<T>>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c421606d7e0399209a2a6d62659a60ff631a101/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L255)

Split a borrowed span into disjoint grains and return a handle joining every admitted chunk.

- **label**: Owned diagnostic name and optional category for this work.

- **values**: Borrowed range; keep its elements alive until the returned handle joins all chunks.

- **grain**: Positive maximum elements per dispatched chunk.

- **function**: Capture-free callback invoked with an executor-created context.

