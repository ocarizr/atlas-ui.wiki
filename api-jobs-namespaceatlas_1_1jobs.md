# atlas::jobs

[Library index](library-jobs)

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/jobs/include/atlas/jobs/completion_callbacks.hpp#L15)



- [atlas::jobs::access_guard](api-jobs-classatlas_1_1jobs_1_1access__guard)

- [atlas::jobs::completion_callbacks](api-jobs-classatlas_1_1jobs_1_1completion__callbacks)

- [atlas::jobs::duration_distribution](api-jobs-structatlas_1_1jobs_1_1duration__distribution)

- [atlas::jobs::graph_error](api-jobs-classatlas_1_1jobs_1_1graph__error)

- [atlas::jobs::graph_handle](api-jobs-classatlas_1_1jobs_1_1graph__handle)

- [atlas::jobs::job_callback](api-jobs-classatlas_1_1jobs_1_1job__callback)

- [atlas::jobs::job_cancelled](api-jobs-classatlas_1_1jobs_1_1job__cancelled)

- [atlas::jobs::job_capacity_exceeded](api-jobs-classatlas_1_1jobs_1_1job__capacity__exceeded)

- [atlas::jobs::job_context](api-jobs-classatlas_1_1jobs_1_1job__context)

- [atlas::jobs::job_diagnostic](api-jobs-structatlas_1_1jobs_1_1job__diagnostic)

- [atlas::jobs::job_dispatcher](api-jobs-classatlas_1_1jobs_1_1job__dispatcher)

- [atlas::jobs::job_failure](api-jobs-structatlas_1_1jobs_1_1job__failure)

- [atlas::jobs::job_graph](api-jobs-classatlas_1_1jobs_1_1job__graph)

- [atlas::jobs::job_handle](api-jobs-classatlas_1_1jobs_1_1job__handle)

- [atlas::jobs::job_id](api-jobs-classatlas_1_1jobs_1_1job__id)

- [atlas::jobs::job_label](api-jobs-structatlas_1_1jobs_1_1job__label)

- [atlas::jobs::job_observer](api-jobs-classatlas_1_1jobs_1_1job__observer)

- [atlas::jobs::job_options](api-jobs-structatlas_1_1jobs_1_1job__options)

- [atlas::jobs::job_sanitizer_error](api-jobs-classatlas_1_1jobs_1_1job__sanitizer__error)

- [atlas::jobs::job_sanitizer_options](api-jobs-structatlas_1_1jobs_1_1job__sanitizer__options)

- [atlas::jobs::job_sanitizer_report](api-jobs-structatlas_1_1jobs_1_1job__sanitizer__report)

- [atlas::jobs::job_statistics](api-jobs-structatlas_1_1jobs_1_1job__statistics)

- [atlas::jobs::job_system](api-jobs-classatlas_1_1jobs_1_1job__system)

- [atlas::jobs::job_system_options](api-jobs-structatlas_1_1jobs_1_1job__system__options)

- [atlas::jobs::job_trace_report](api-jobs-structatlas_1_1jobs_1_1job__trace__report)

- [atlas::jobs::memory_access](api-jobs-structatlas_1_1jobs_1_1memory__access)

- [atlas::jobs::nonblocking_scope](api-jobs-classatlas_1_1jobs_1_1nonblocking__scope)

- [atlas::jobs::range_policy](api-jobs-structatlas_1_1jobs_1_1range__policy)

- [atlas::jobs::scheduler_profile_report](api-jobs-structatlas_1_1jobs_1_1scheduler__profile__report)

- [atlas::jobs::scratch_options](api-jobs-structatlas_1_1jobs_1_1scratch__options)

- [atlas::jobs::scratch_statistics](api-jobs-structatlas_1_1jobs_1_1scratch__statistics)

- [atlas::jobs::task_event](api-jobs-structatlas_1_1jobs_1_1task__event)

- [atlas::jobs::task_handle](api-jobs-classatlas_1_1jobs_1_1task__handle)

- [atlas::jobs::task_timing](api-jobs-structatlas_1_1jobs_1_1task__timing)

- [atlas::jobs::task_trace](api-jobs-structatlas_1_1jobs_1_1task__trace)

## Enum

<a name="completion__callbacks_8hpp_1a68db37ba8c8c7e0619d3b196f8a8e9b5"></a>

### `completion_event`

```cpp
completion_event
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/jobs/include/atlas/jobs/completion_callbacks.hpp#L30)

Terminal source-result filters for separately observable origin-thread notifications.

<a name="completion__callbacks_8hpp_1a68db37ba8c8c7e0619d3b196f8a8e9b5ad9a22d7a8178d5b42a8750123cbfe5b1"></a>

#### `complete`

Observe every terminal result of the completed source.

<a name="completion__callbacks_8hpp_1a68db37ba8c8c7e0619d3b196f8a8e9b5a260ca9dd8a4577fc00b7bd5810298076"></a>

#### `success`

Observe only successful source completion.

<a name="completion__callbacks_8hpp_1a68db37ba8c8c7e0619d3b196f8a8e9b5a3ee28fe1a60c95b89d29317f122c7021"></a>

#### `failure`

Observe only a failed source result.

<a name="completion__callbacks_8hpp_1a68db37ba8c8c7e0619d3b196f8a8e9b5a38881e0a24039dc2621e1d6f86cb71f7"></a>

#### `cancelled`

Terminal cooperative cancellation, distinct from a real callback failure.

<a name="completion__callbacks_8hpp_1a68db37ba8c8c7e0619d3b196f8a8e9b5ae52e279299e912838f689d4380c81f4a"></a>

#### `skipped`

Body suppressed because its source/prerequisite outcome did not allow execution.

<a name="job__graph_8hpp_1a93ead971598e271d23b9e5de8fb1b81b"></a>

### `job_status`

```cpp
job_status
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/jobs/include/atlas/jobs/job_graph.hpp#L53)

Direct/graph execution states; only terminal publication makes results immutable.

<a name="job__graph_8hpp_1a93ead971598e271d23b9e5de8fb1b81ba7c6c2e5d48ab37a007cbf70d3ea25fa4"></a>

#### `pending`

Admitted work whose prerequisites have not yet made it eligible.

<a name="job__graph_8hpp_1a93ead971598e271d23b9e5de8fb1b81bab2fdab230a2c39f3595a947861863cb7"></a>

#### `ready`

Eligible work waiting for a worker or its origin-thread notification turn.

<a name="job__graph_8hpp_1a93ead971598e271d23b9e5de8fb1b81ba75101dcdfc88455bcafc9e53e0b06689"></a>

#### `running`

Callback execution has started on its assigned thread.

<a name="job__graph_8hpp_1a93ead971598e271d23b9e5de8fb1b81ba9b1751bd331d17d4f91c2c61c1d43560"></a>

#### `succeeded`

Successful terminal result after descendants and scoped cleanup finish.

<a name="job__graph_8hpp_1a93ead971598e271d23b9e5de8fb1b81ba26934eb377001f66e37289a5c93fe284"></a>

#### `failed`

Terminal real failure retaining its original cause.

<a name="job__graph_8hpp_1a93ead971598e271d23b9e5de8fb1b81bae52e279299e912838f689d4380c81f4a"></a>

#### `skipped`

Body suppressed because its source/prerequisite outcome did not allow execution.

<a name="job__graph_8hpp_1a93ead971598e271d23b9e5de8fb1b81ba4241fa2b72e1a280382aee64f7d316d7"></a>

#### `joining`

Body has returned while descendants or scoped cleanup still contribute to completion.

<a name="job__graph_8hpp_1a93ead971598e271d23b9e5de8fb1b81ba38881e0a24039dc2621e1d6f86cb71f7"></a>

#### `cancelled`

Terminal cooperative cancellation, distinct from a real callback failure.

<a name="job__policy_8hpp_1a920a8ade3b0644e7b296bb814d0e1c3d"></a>

### `range_execution`

```cpp
range_execution
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/jobs/include/atlas/jobs/job_policy.hpp#L16)

Explicit range assignment; neither mode executes on the submitting coordinator.

<a name="job__policy_8hpp_1a920a8ade3b0644e7b296bb814d0e1c3daa0e6aa3f5109dc15b489f628b2f01028"></a>

#### `chunks`

Schedule one child per chunk when the range exceeds the grain.

<a name="job__policy_8hpp_1a920a8ade3b0644e7b296bb814d0e1c3da59fb105149dbbfd1e9566d9577b57bfc"></a>

#### `single_task`

Execute bounded chunks in order inside one scheduled range task.

<a name="job__policy_8hpp_1a8badee7d579f8515e01c5071a381c0c7"></a>

### `job_priority`

```cpp
job_priority
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/jobs/include/atlas/jobs/job_policy.hpp#L48)

Weighted high/normal/background dispatch classes, not preemption or real-time deadlines.

<a name="job__policy_8hpp_1a8badee7d579f8515e01c5071a381c0c7a8d966b2253a917086c8604959e152243"></a>

#### `high`

Highest weighted service class; it does not preempt callbacks already running.

<a name="job__policy_8hpp_1a8badee7d579f8515e01c5071a381c0c7afea087517c26fadd409bd4b9dc642555"></a>

#### `normal`

Default weighted service class used by ordinary and legacy work.

<a name="job__policy_8hpp_1a8badee7d579f8515e01c5071a381c0c7ad229bbf31eaeebc7c88897732d8b932d"></a>

#### `background`

Lowest weighted service class with progress while continuously ready.

<a name="job__result_8hpp_1abf42a62e328bfcd56adddc6600e46837"></a>

### `job_errc`

```cpp
job_errc
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/jobs/include/atlas/jobs/job_result.hpp#L16)

Scheduler failure categories, distinct from terminal execution status.

<a name="job__result_8hpp_1abf42a62e328bfcd56adddc6600e46837a6f1c0a920d06d059ab538f86fd5935e3"></a>

#### `callback_failed`

Explicit application failure.

<a name="job__result_8hpp_1abf42a62e328bfcd56adddc6600e46837a38881e0a24039dc2621e1d6f86cb71f7"></a>

#### `cancelled`

Cooperative cancellation.

<a name="job__result_8hpp_1abf42a62e328bfcd56adddc6600e46837a149e416253dc54d03eaa82c54c4bccae"></a>

#### `ownership_violation`

Declared access outlived its callback.

<a name="job__result_8hpp_1abf42a62e328bfcd56adddc6600e46837a660f62d2572a913a2199a22ef05ed365"></a>

#### `delivery_failed`

Notification lost its delivery thread.

<a name="job__result_8hpp_1abf42a62e328bfcd56adddc6600e46837ab7d48952407b207a3ac43119390ca8d2"></a>

#### `capacity_exceeded`

Insufficient scheduler capacity.

<a name="job__result_8hpp_1abf42a62e328bfcd56adddc6600e46837a69fb42965f6faa270326ea477471f2ab"></a>

#### `legacy_exception`

An exception crossed a legacy callback boundary.

<a name="job__result_8hpp_1abf42a62e328bfcd56adddc6600e46837a4f718817b2ba03f2a4fd0498b09b9204"></a>

#### `invalid_handle`

No such execution.

<a name="job__result_8hpp_1abf42a62e328bfcd56adddc6600e46837ae70f87ee6c385d23a8bb04087aca2025"></a>

#### `not_ready`

Completion has not yet been published.

<a name="job__sanitizer_8hpp_1a5841ab629c3925e9f39a0147411e1fd3"></a>

### `access_mode`

```cpp
access_mode
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/jobs/include/atlas/jobs/job_sanitizer.hpp#L26)

Declared read/write intent used by the optional live-scope checker.

<a name="job__sanitizer_8hpp_1a5841ab629c3925e9f39a0147411e1fd3aecae13117d6f0584c25a9da6c8f8415e"></a>

#### `read`

Allow shared declared read scopes on the region.

<a name="job__sanitizer_8hpp_1a5841ab629c3925e9f39a0147411e1fd3aefb2a684e4afb7d55e6147fbe5a332ee"></a>

#### `write`

Require exclusive declared write access against overlapping live scopes.

<a name="job__sanitizer_8hpp_1ad9714ef9b714dd59fed155732b323d4d"></a>

### `diagnostic_kind`

```cpp
diagnostic_kind
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/jobs/include/atlas/jobs/job_sanitizer.hpp#L67)

Declared-access contract violation or cache-line contention heuristic.

<a name="job__sanitizer_8hpp_1ad9714ef9b714dd59fed155732b323d4da7c8d64ed7a3bcbdbb8838bc5eb94d8cf"></a>

#### `conflicting_access`

Overlapping declared write/read or write/write scopes from different jobs.

<a name="job__sanitizer_8hpp_1ad9714ef9b714dd59fed155732b323d4da5a713ed20e967551c1e6ffa2451f339c"></a>

#### `possible_false_sharing`

Disjoint declared regions share an assumed cache line; this is advisory.

<a name="job__sanitizer_8hpp_1ad9714ef9b714dd59fed155732b323d4da54a2fa4d03ff05b117bec66b54bff4ec"></a>

#### `escaped_access`

A guard survived its callback and cannot safely keep a live registration.

<a name="job__sanitizer_8hpp_1a475c823824b7faf93b1aa5e81f6fd9f2"></a>

### `diagnostic_severity`

```cpp
diagnostic_severity
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/jobs/include/atlas/jobs/job_sanitizer.hpp#L77)

Error versus advisory warning classification for bounded access diagnostics.

<a name="job__sanitizer_8hpp_1a475c823824b7faf93b1aa5e81f6fd9f2acb5e100e5a9a3e7f6d1fd97512215282"></a>

#### `error`

Failure-level logging or a rejected declared-access contract violation.

<a name="job__sanitizer_8hpp_1a475c823824b7faf93b1aa5e81f6fd9f2a7b83d3f08fa392b79e3f553b585971cd"></a>

#### `warning`

Advisory severity that does not itself fail a task.

<a name="scheduler__profile_8hpp_1a56c7add9c93ef4bf1c9fa0a8c2be367a"></a>

### `scheduler_metric`

```cpp
scheduler_metric
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/jobs/include/atlas/jobs/scheduler_profile.hpp#L13)

Independently measured intervals; nested intervals must not be summed as CPU time.

<a name="scheduler__profile_8hpp_1a56c7add9c93ef4bf1c9fa0a8c2be367aaded08ce0fb0603aac3bc8c9e7a79de45"></a>

#### `lock_wait`

Scheduler mutex acquisition, including condition-wait reacquisition.

<a name="scheduler__profile_8hpp_1a56c7add9c93ef4bf1c9fa0a8c2be367aa1bac2882d571f72328607badb3b866f6"></a>

#### `contended_lock_wait`

Acquisitions whose initial diagnostic try_lock failed.

<a name="scheduler__profile_8hpp_1a56c7add9c93ef4bf1c9fa0a8c2be367aa1fa5d809ddd98ff1c406b1162092a450"></a>

#### `lock_hold`

Scheduler mutex ownership, excluding time parked on a condition.

<a name="scheduler__profile_8hpp_1a56c7add9c93ef4bf1c9fa0a8c2be367aaa5cc63a7b92a2e5f094674dc2d234041"></a>

#### `task_preparation`

Task state, queue entry, labels and options; payload binding precedes it.

<a name="scheduler__profile_8hpp_1a56c7add9c93ef4bf1c9fa0a8c2be367aa70186d82ddf344cea140ae17de27cba7"></a>

#### `prerequisite_preparation`

Prerequisite validation, deduplication and prepared edges.

<a name="scheduler__profile_8hpp_1a56c7add9c93ef4bf1c9fa0a8c2be367aa47030478c596aaa90d746cf250229b28"></a>

#### `admission_validation`

Under-lock parent/cycle/shutdown/identity validation.

<a name="scheduler__profile_8hpp_1a56c7add9c93ef4bf1c9fa0a8c2be367aac9158fe9ba5e1791b94807bb5b6707f9"></a>

#### `ready_publication`

Mark ready and link into the eligible queue.

<a name="scheduler__profile_8hpp_1a56c7add9c93ef4bf1c9fa0a8c2be367aa5955310ae2c3d3229ac40fbb085178d7"></a>

#### `queue_selection`

Weighted shared/affine work selection.

<a name="scheduler__profile_8hpp_1a56c7add9c93ef4bf1c9fa0a8c2be367aa982160f4151d34432972b0d8a75c6524"></a>

#### `parent_join`

Child outcome inheritance and parent contribution release.

<a name="scheduler__profile_8hpp_1a56c7add9c93ef4bf1c9fa0a8c2be367aa5bfc897d17a3b6c9efc35f3f85c8342d"></a>

#### `completion`

Under-lock terminal publication, trace and successor release.

<a name="scheduler__profile_8hpp_1a56c7add9c93ef4bf1c9fa0a8c2be367aae2942a04780e223b215eb8b663cf5353"></a>

#### `count`

Number of independently retained distributions.

## Typedef

<a name="job__result_8hpp_1aaf5c268d045157a002db4cf884b7b550"></a>

### `job_result`

```cpp
using atlas::jobs::job_result = atlas::result<void, job_failure>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/jobs/include/atlas/jobs/job_result.hpp#L37)

Explicit completion. An empty success carries no diagnostic data.

<a name="task__handle_8hpp_1a676116c9d6bfff5d27ce6a0801dbf70a"></a>

### `job_error`

```cpp
using atlas::jobs::job_error = graph_error
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/jobs/include/atlas/jobs/task_handle.hpp#L19)

Named direct-task failure retaining the same stable original-cause contract as [graph_error](api-jobs-classatlas_1_1jobs_1_1graph__error).

## Func

<a name="execution_8hpp_1a8e164ee620040cc3dc9f143ae4bb67b9"></a>

### `is_coordinator_thread`

```cpp
bool atlas::jobs::is_coordinator_thread() noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/jobs/include/atlas/jobs/execution.hpp#L10)

Whether this thread may perform blocking coordination outside jobs and observers.

<a name="execution_8hpp_1ae15724731231b1a1b96d7cd5ce8c4406"></a>

### `require_coordinator_thread`

```cpp
void atlas::jobs::require_coordinator_thread()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/jobs/include/atlas/jobs/execution.hpp#L28)

Throw from workers, executing callbacks or terminal observers before admitting work that requires a coordinator wait.

<a name="job__sanitizer_8hpp_1a690727eaa2217d01c680a15916dc9a0a"></a>

### `read_access`

```cpp
template <typename T, std::size_t Extent>
memory_access atlas::jobs::read_access(std::span< T, Extent > values)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/jobs/include/atlas/jobs/job_sanitizer.hpp#L50)

Describe a borrowed read region; the declaration does not perform or own the access.

- **values**: Borrowed range; keep its elements alive until the returned handle joins all chunks.

<a name="job__sanitizer_8hpp_1aaa861a8ce9e9e2509c8998aa60b3472b"></a>

### `write_access`

```cpp
template <typename T, std::size_t Extent>
memory_access atlas::jobs::write_access(std::span< T, Extent > values)
requires (!std::is_const_v<T>)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/jobs/include/atlas/jobs/job_sanitizer.hpp#L61)

Describe a borrowed mutable region; const spans cannot request write access.

- **values**: Borrowed range; keep its elements alive until the returned handle joins all chunks.

