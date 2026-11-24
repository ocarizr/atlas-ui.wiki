# atlas::jobs::job_statistics

[Library index](library-jobs)

[Source](https://github.com/ocarizr/atlas-ui/blob/7482338358c1a44755efa4cb7a22127859a8d744/libs/jobs/include/atlas/jobs/job_system.hpp#L72)

Observational pool counts; queued/running/waiting and terminal totals describe different states.

## Public Attrib

<a name="structatlas_1_1jobs_1_1job__statistics_1a3b58c9c9d21b501ec330c810226d8fec"></a>

### `workers`

```cpp
std::size_t atlas::jobs::job_statistics::workers
```

[Source](https://github.com/ocarizr/atlas-ui/blob/7482338358c1a44755efa4cb7a22127859a8d744/libs/jobs/include/atlas/jobs/job_system.hpp#L75)

Number of persistent workers owned by this pool.

<a name="structatlas_1_1jobs_1_1job__statistics_1aa398e4aa661a2755abbe2a751357f799"></a>

### `queued`

```cpp
std::size_t atlas::jobs::job_statistics::queued
```

[Source](https://github.com/ocarizr/atlas-ui/blob/7482338358c1a44755efa4cb7a22127859a8d744/libs/jobs/include/atlas/jobs/job_system.hpp#L77)

Work ready for dispatch, excluding currently executing callbacks.

<a name="structatlas_1_1jobs_1_1job__statistics_1ae778b8fcc43c5988d4c85e1c7f740263"></a>

### `running`

```cpp
std::size_t atlas::jobs::job_statistics::running
```

[Source](https://github.com/ocarizr/atlas-ui/blob/7482338358c1a44755efa4cb7a22127859a8d744/libs/jobs/include/atlas/jobs/job_system.hpp#L79)

Callbacks currently executing on CPU workers.

<a name="structatlas_1_1jobs_1_1job__statistics_1ae1fadf63aaad5edb0aa8ea87add5be62"></a>

### `submitted`

```cpp
std::size_t atlas::jobs::job_statistics::submitted
```

[Source](https://github.com/ocarizr/atlas-ui/blob/7482338358c1a44755efa4cb7a22127859a8d744/libs/jobs/include/atlas/jobs/job_system.hpp#L81)

Lifetime count of admitted callbacks/tasks.

<a name="structatlas_1_1jobs_1_1job__statistics_1aa7e478fb57a0701d7366ab43d263b2b5"></a>

### `completed`

```cpp
std::size_t atlas::jobs::job_statistics::completed
```

[Source](https://github.com/ocarizr/atlas-ui/blob/7482338358c1a44755efa4cb7a22127859a8d744/libs/jobs/include/atlas/jobs/job_system.hpp#L83)

Lifetime terminal count, including failed, skipped and cancelled tasks.

<a name="structatlas_1_1jobs_1_1job__statistics_1aefb58ab9567ec7db4d645c253cd49f2e"></a>

### `waiting`

```cpp
std::size_t atlas::jobs::job_statistics::waiting
```

[Source](https://github.com/ocarizr/atlas-ui/blob/7482338358c1a44755efa4cb7a22127859a8d744/libs/jobs/include/atlas/jobs/job_system.hpp#L85)

Accepted tasks awaiting prerequisites, descendants or cleanup.

Terminal jobs, including failed and skipped jobs.

<a name="structatlas_1_1jobs_1_1job__statistics_1a8e0a39b1dd8b8aa8f73d9ce3a2665576"></a>

### `failed`

```cpp
std::size_t atlas::jobs::job_statistics::failed
```

[Source](https://github.com/ocarizr/atlas-ui/blob/7482338358c1a44755efa4cb7a22127859a8d744/libs/jobs/include/atlas/jobs/job_system.hpp#L87)

Lifetime real-failure outcomes, including parents inheriting descendant failures.

Jobs awaiting prerequisites, children, or cleanup.

<a name="structatlas_1_1jobs_1_1job__statistics_1a57e92fdf9d4371688774a13f2d6b6f1d"></a>

### `skipped`

```cpp
std::size_t atlas::jobs::job_statistics::skipped
```

[Source](https://github.com/ocarizr/atlas-ui/blob/7482338358c1a44755efa4cb7a22127859a8d744/libs/jobs/include/atlas/jobs/job_system.hpp#L89)

Bodies suppressed by unsuccessful prerequisites.

Failed outcomes, including parents with failed children.

<a name="structatlas_1_1jobs_1_1job__statistics_1a833bd3901e74ebd02a308e69878643b6"></a>

### `callbacks_dispatched_by_priority`

```cpp
std::array<std::size_t, 3> atlas::jobs::job_statistics::callbacks_dispatched_by_priority
```

[Source](https://github.com/ocarizr/atlas-ui/blob/7482338358c1a44755efa4cb7a22127859a8d744/libs/jobs/include/atlas/jobs/job_system.hpp#L91)

Origin-affine callback dispatch totals indexed by priority class.

Callbacks suppressed by failed/cancelled prerequisites.

<a name="structatlas_1_1jobs_1_1job__statistics_1a145fafd0d2e2f37df44bebb38337d813"></a>

### `caller_dispatched`

```cpp
std::size_t atlas::jobs::job_statistics::caller_dispatched
```

[Source](https://github.com/ocarizr/atlas-ui/blob/7482338358c1a44755efa4cb7a22127859a8d744/libs/jobs/include/atlas/jobs/job_system.hpp#L93)

Notifications executed by coordinator threads rather than workers.

<a name="structatlas_1_1jobs_1_1job__statistics_1ad4cd1a2b1376443a2a36e2b5fc2caa3d"></a>

### `cancelled`

```cpp
std::size_t atlas::jobs::job_statistics::cancelled
```

[Source](https://github.com/ocarizr/atlas-ui/blob/7482338358c1a44755efa4cb7a22127859a8d744/libs/jobs/include/atlas/jobs/job_system.hpp#L95)

Lifetime cooperative cancellation outcomes, including joined cancelled children.

Notification tasks executed by caller threads.

<a name="structatlas_1_1jobs_1_1job__statistics_1a3d77a7afe2eec4279501c29e7fb01ee2"></a>

### `queued_by_priority`

```cpp
std::array<std::size_t, 3> atlas::jobs::job_statistics::queued_by_priority
```

[Source](https://github.com/ocarizr/atlas-ui/blob/7482338358c1a44755efa4cb7a22127859a8d744/libs/jobs/include/atlas/jobs/job_system.hpp#L97)

Ready task counts indexed by high/normal/background priority.

Cancelled outcomes, including parents joining cancelled children.

<a name="structatlas_1_1jobs_1_1job__statistics_1a2e9fe7ba4ee7ecda700aad6b2486320a"></a>

### `dispatched_by_priority`

```cpp
std::array<std::size_t, 3> atlas::jobs::job_statistics::dispatched_by_priority
```

[Source](https://github.com/ocarizr/atlas-ui/blob/7482338358c1a44755efa4cb7a22127859a8d744/libs/jobs/include/atlas/jobs/job_system.hpp#L99)

Observed dispatch totals indexed by high/normal/background priority.

