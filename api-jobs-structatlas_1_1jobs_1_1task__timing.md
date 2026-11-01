# atlas::jobs::task_timing

[Library index](library-jobs)

[Source](https://github.com/ocarizr/atlas-ui/blob/280fa9bb495dc9651f7b585c46d352ce3a9f592f/libs/jobs/include/atlas/jobs/task_handle.hpp#L32)

Terminal durations separating prerequisite, ready queue, body and descendant-join costs.

## Public Attrib

<a name="structatlas_1_1jobs_1_1task__timing_1a696253f4adbe5d56ca475df0f85b6e4e"></a>

### `dependency_wait`

```cpp
std::chrono::nanoseconds atlas::jobs::task_timing::dependency_wait
```

[Source](https://github.com/ocarizr/atlas-ui/blob/280fa9bb495dc9651f7b585c46d352ce3a9f592f/libs/jobs/include/atlas/jobs/task_handle.hpp#L35)

Time between submission and prerequisite eligibility.

<a name="structatlas_1_1jobs_1_1task__timing_1a59c29de7dcc095156d94fe97c0368597"></a>

### `queue_wait`

```cpp
std::chrono::nanoseconds atlas::jobs::task_timing::queue_wait
```

[Source](https://github.com/ocarizr/atlas-ui/blob/280fa9bb495dc9651f7b585c46d352ce3a9f592f/libs/jobs/include/atlas/jobs/task_handle.hpp#L37)

Time spent eligible but waiting for execution.

<a name="structatlas_1_1jobs_1_1task__timing_1a021fa5a75ce3e7bf1e98850ff04be554"></a>

### `execution`

```cpp
std::chrono::nanoseconds atlas::jobs::task_timing::execution
```

[Source](https://github.com/ocarizr/atlas-ui/blob/280fa9bb495dc9651f7b585c46d352ce3a9f592f/libs/jobs/include/atlas/jobs/task_handle.hpp#L39)

Time spent inside the callback body, excluding descendant join time.

<a name="structatlas_1_1jobs_1_1task__timing_1a9b56f60e51ea698b0078cd440cde3770"></a>

### `join`

```cpp
std::chrono::nanoseconds atlas::jobs::task_timing::join
```

[Source](https://github.com/ocarizr/atlas-ui/blob/280fa9bb495dc9651f7b585c46d352ce3a9f592f/libs/jobs/include/atlas/jobs/task_handle.hpp#L41)

Time between body return and final scoped completion.

<a name="structatlas_1_1jobs_1_1task__timing_1ad6653f06b0e28b1d8adad3f87d36906e"></a>

### `total`

```cpp
std::chrono::nanoseconds atlas::jobs::task_timing::total
```

[Source](https://github.com/ocarizr/atlas-ui/blob/280fa9bb495dc9651f7b585c46d352ce3a9f592f/libs/jobs/include/atlas/jobs/task_handle.hpp#L43)

End-to-end duration from admission through terminal scoped cleanup.

