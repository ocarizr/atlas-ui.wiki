# atlas::jobs::detail

[Library index](library-jobs)

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/jobs/include/atlas/jobs/completion_callbacks.hpp#L44)



- [atlas::jobs::detail::range_access](api-jobs-structatlas_1_1jobs_1_1detail_1_1range__access)

- [atlas::jobs::detail::range_chunk](api-jobs-structatlas_1_1jobs_1_1detail_1_1range__chunk)

- [atlas::jobs::detail::range_payload](api-jobs-structatlas_1_1jobs_1_1detail_1_1range__payload)

- [atlas::jobs::detail::ready_task](api-jobs-structatlas_1_1jobs_1_1detail_1_1ready__task)

## Typedef

<a name="completion__callbacks_8hpp_1a1176f408176abcacfe883fddb1f0a1f7"></a>

### `callback_body`

```cpp
using atlas::jobs::detail::callback_body = std::function<job_result(job_context&)>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/jobs/include/atlas/jobs/completion_callbacks.hpp#L58)

Type-erased notification body retained until origin-affine delivery/cleanup.

<a name="job__dispatcher_8hpp_1a74c509f8054d122da4bab7d58e91b79d"></a>

### `task_body`

```cpp
using atlas::jobs::detail::task_body = std::function<job_result(job_context&)>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L51)

Type-erased executor callback; explicit input ownership is established before admission.

## Var

<a name="job__dispatcher_8hpp_1ae450f93bf41cd0b3db054a3d893a2712"></a>

### `ready_batch_capacity`

```cpp
std::size_t atlas::jobs::detail::ready_batch_capacity = 8
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L53)

Bounded stack staging amortizes publication without changing logical chunk identity.

## Func

<a name="completion__callbacks_8hpp_1af8a2585764166b82a132c5cbe50ed5fd"></a>

### `require_event`

```cpp
void atlas::jobs::detail::require_event(completion_event event)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/jobs/include/atlas/jobs/completion_callbacks.hpp#L49)

Reject completion-event values outside the supported filter set.

- **event**: Terminal outcome filter; notification failures never replace source outcomes.

<a name="completion__callbacks_8hpp_1abd35eb1d3136e26c1de673c6ea76d5d5"></a>

### `matches`

```cpp
bool atlas::jobs::detail::matches(completion_event event, job_status status) noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/jobs/include/atlas/jobs/completion_callbacks.hpp#L63)

Determine whether a terminal source outcome satisfies this notification filter.

- **event**: Terminal outcome filter; notification failures never replace source outcomes.

- **status**: Published terminal status to compare against the filter.

<a name="completion__callbacks_8hpp_1a6e217d82a15698ab66de54ab526f6946"></a>

### `require_callback`

```cpp
template <typename Function>
void atlas::jobs::detail::require_callback(const Function &function)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/jobs/include/atlas/jobs/completion_callbacks.hpp#L85)

Reject null completion callback pointers before registration.

- **function**: Capture-free callback invoked with an executor-created context.

<a name="completion__callbacks_8hpp_1ab465f02bca2946e336a4fea86d5517f2"></a>

### `bind_callback`

```cpp
template <completion_function Function>
callback_body atlas::jobs::detail::bind_callback(completion_event event, task_handle source, Function function)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/jobs/include/atlas/jobs/completion_callbacks.hpp#L103)

Retain the completed source and explicit notification input, invoking only the selected outcome filter.

- **event**: Terminal outcome filter; notification failures never replace source outcomes.

- **source**: Completed-source handle belonging to the originating runtime/thread.

- **function**: Capture-free callback invoked with an executor-created context.

<a name="completion__callbacks_8hpp_1a7586ebdc02fb7248d812efead9183fdb"></a>

### `bind_callback`

```cpp
template <typename Data, typename Function>
callback_body atlas::jobs::detail::bind_callback(completion_event event, task_handle source, Data data, Function function)
requires completion_data_function<Function, Data>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/jobs/include/atlas/jobs/completion_callbacks.hpp#L128)

Retain the completed source and explicit notification input, invoking only the selected outcome filter.

- **event**: Terminal outcome filter; notification failures never replace source outcomes.

- **source**: Completed-source handle belonging to the originating runtime/thread.

- **data**: Explicit input retained until this scope and attached descendants finish; borrowed targets must remain valid.

- **function**: Capture-free callback invoked with an executor-created context.

<a name="range__jobs_8hpp_1a2a93565770e7b0638dcbc48bc6b74ce9"></a>

### `run_chunk`

```cpp
template <typename T, typename Function>
job_result atlas::jobs::detail::run_chunk(job_context &context, range_chunk< T, Function > &payload)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/jobs/include/atlas/jobs/detail/range_jobs.hpp#L24)

Execute one borrowed range chunk with its declared access guard held.

- **context**: Executor-provided access and cancellation capabilities.

- **payload**: Borrowed chunk and copied range callable.

<a name="range__jobs_8hpp_1a21670fc90fb2f83a867e0a2a34cc913a"></a>

### `run_ranges`

```cpp
template <typename T, typename Function>
job_result atlas::jobs::detail::run_ranges(job_context &context, range_payload< T, Function > &payload)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/jobs/include/atlas/jobs/detail/range_jobs.hpp#L57)

Validate span/grain inputs and join all admitted chunks, preserving the small-range path.

- **context**: Executor-provided child-dispatch and cancellation capabilities.

- **payload**: Borrowed range, chunk size and copied range callable.

<a name="range__jobs_8hpp_1a9cea35cbf67727d8633dcad7557756e2"></a>

### `require_range_policy`

```cpp
void atlas::jobs::detail::require_range_policy(range_policy policy)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/jobs/include/atlas/jobs/detail/range_jobs.hpp#L134)

Reject invalid policies before scheduler admission, including for empty input.

<a name="job__dispatcher_8hpp_1a1ecce327c7dea740089281b740aa6a32"></a>

### `require_function`

```cpp
template <typename Function>
void atlas::jobs::detail::require_function(const Function &function)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L74)

Reject null callback pointers before any work is admitted.

- **function**: Capture-free callback invoked with an executor-created context.

<a name="job__dispatcher_8hpp_1af91ea94b596145d325f510ea4d056830"></a>

### `bind_job`

```cpp
template <typename Data, typename Function>
task_body atlas::jobs::detail::bind_job(Data data, Function function)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L90)

Retain explicit input with its capture-free function until scoped execution cleanup.

- **data**: Explicit input retained until this scope and attached descendants finish; borrowed targets must remain valid.

- **function**: Capture-free callback invoked with an executor-created context.

<a name="job__dispatcher_8hpp_1a3b8ee5effe576936ae00a608d54da8f2"></a>

### `bind_context`

```cpp
template <context_function Function>
task_body atlas::jobs::detail::bind_context(Function function)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L133)

Validate and adapt a capture-free context-only callback.

- **function**: Capture-free callback invoked with an executor-created context.

<a name="job__result_8hpp_1aac1e1e8759e08dd3c659d02eec7c0f2f"></a>

### `invoke_job`

```cpp
template <class Function, class... Args>
job_result atlas::jobs::detail::invoke_job(Function &function, Args &&... args)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/jobs/include/atlas/jobs/job_result.hpp#L51)

Normalize accepted callbacks and internal scheduling adapters without dropping results.

