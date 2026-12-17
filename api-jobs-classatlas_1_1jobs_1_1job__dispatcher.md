# atlas::jobs::job_dispatcher

[Library index](library-jobs)

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L150)

A non-owning client of the application's one worker pool. Obtain by injection. Submission methods share the pool's record budget and throw [job_capacity_exceeded](api-jobs-classatlas_1_1jobs_1_1job__capacity__exceeded) when a complete request does not fit. Rejected input is released without publishing work. Completed result handles and dependency markers can continue to consume capacity.

## Public Func

<a name="classatlas_1_1jobs_1_1job__dispatcher_1acf113f7166238f07c6e643637ed3d018"></a>

### `callbacks`

```cpp
completion_callbacks atlas::jobs::job_dispatcher::callbacks() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L154)

Return the origin-thread registration interface for completion notifications.

<a name="classatlas_1_1jobs_1_1job__dispatcher_1ab2d9c62b1125986a82187e77cde409cf"></a>

### `with_options`

```cpp
job_dispatcher atlas::jobs::job_dispatcher::with_options(job_options options) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L159)

Create a non-owning dispatch view with explicit priority and cooperative cancellation policy.

- **options**: Explicit validated configuration/policy for this instance.

<a name="classatlas_1_1jobs_1_1job__dispatcher_1a190d48a38312a38013ae920bf40cc9af"></a>

### `run`

```cpp
template <context_function Function>
task_handle atlas::jobs::job_dispatcher::run(job_label label, Function function) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L166)

Dispatch an independent root on the shared worker pool; it does not inherit a caller's child lifetime.

- **label**: Owned diagnostic name and optional category for this work.

- **function**: Capture-free callback invoked with an executor-created context.

<a name="classatlas_1_1jobs_1_1job__dispatcher_1a065f7c73cdbd0ec7ba9c02be4f52a028"></a>

### `after`

```cpp
template <context_function Function>
task_handle atlas::jobs::job_dispatcher::after(const task_handle &prerequisite, job_label label, Function function) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L178)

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

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L190)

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

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L203)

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

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L219)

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

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L234)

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

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L251)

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

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L268)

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

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L279)

Create a named fan-in task that completes after its prerequisites succeed.

- **label**: Owned diagnostic name and optional category for this work.

- **prerequisites**: Earlier tasks whose successful completion makes this body eligible.

<a name="classatlas_1_1jobs_1_1job__dispatcher_1a1fe4a63029803a8db58036f433ecafd4"></a>

### `fence`

```cpp
task_handle atlas::jobs::job_dispatcher::fence(job_label label, std::initializer_list< task_handle > prerequisites) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L284)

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

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L299)

Split a borrowed span into disjoint grains and return a handle joining every admitted chunk.

Scope rejection throws [job_capacity_exceeded](api-jobs-classatlas_1_1jobs_1_1job__capacity__exceeded) at submission. Later chunk rejection fails the returned scope with [job_error](api-jobs-namespaceatlas_1_1jobs#task__handle_8hpp_1a676116c9d6bfff5d27ce6a0801dbf70a) after accepted chunks join; partial writes remain.


- **label**: Owned diagnostic name and optional category for this work.

- **values**: Borrowed range; keep its elements alive until the returned handle joins all chunks.

- **grain**: Positive maximum elements per dispatched chunk.

- **function**: Capture-free callback invoked with an executor-created context.

<a name="classatlas_1_1jobs_1_1job__dispatcher_1a4b2e84990183351240f0cb2e83867371"></a>

### `parallel_for`

```cpp
template <typename T, typename Function>
task_handle atlas::jobs::job_dispatcher::parallel_for(job_label label, std::span< T > values, range_policy policy, Function function) const
requires job_function<Function, std::span<T>>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L309)

Schedule a borrowed range using an explicit grain and execution policy.

Validate policy and asynchronously submit a joining range root.


- **label**: Owned diagnostic scope name.

- **values**: Borrowed input retained by the caller through all descendant joins.

- **policy**: Positive maximum callback size and explicit execution mode.

- **function**: Capture-free callback invoked on a worker with declared chunk access.

