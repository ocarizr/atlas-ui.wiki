# atlas::jobs::job_statistics

[Library index](library-jobs)

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/jobs/include/atlas/jobs/job_system.hpp#L95)

Observational pool counts; queued/running/waiting and terminal totals describe different states. Execution counts are read under the scheduler lock. Admission fields are independent atomic observations; they do not form a coherent capacity reservation for the caller.

## Public Attrib

<a name="structatlas_1_1jobs_1_1job__statistics_1a3b58c9c9d21b501ec330c810226d8fec"></a>

### `workers`

```cpp
std::size_t atlas::jobs::job_statistics::workers
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/jobs/include/atlas/jobs/job_system.hpp#L98)

Number of persistent workers owned by this pool.

<a name="structatlas_1_1jobs_1_1job__statistics_1aa398e4aa661a2755abbe2a751357f799"></a>

### `queued`

```cpp
std::size_t atlas::jobs::job_statistics::queued
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/jobs/include/atlas/jobs/job_system.hpp#L100)

Work ready for dispatch, excluding currently executing callbacks.

<a name="structatlas_1_1jobs_1_1job__statistics_1ae778b8fcc43c5988d4c85e1c7f740263"></a>

### `running`

```cpp
std::size_t atlas::jobs::job_statistics::running
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/jobs/include/atlas/jobs/job_system.hpp#L102)

Callbacks currently executing on CPU workers.

<a name="structatlas_1_1jobs_1_1job__statistics_1ae1fadf63aaad5edb0aa8ea87add5be62"></a>

### `submitted`

```cpp
std::size_t atlas::jobs::job_statistics::submitted
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/jobs/include/atlas/jobs/job_system.hpp#L104)

Lifetime count of admitted callbacks/tasks.

<a name="structatlas_1_1jobs_1_1job__statistics_1aa7e478fb57a0701d7366ab43d263b2b5"></a>

### `completed`

```cpp
std::size_t atlas::jobs::job_statistics::completed
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/jobs/include/atlas/jobs/job_system.hpp#L106)

Lifetime terminal count, including failed, skipped and cancelled tasks.

<a name="structatlas_1_1jobs_1_1job__statistics_1aefb58ab9567ec7db4d645c253cd49f2e"></a>

### `waiting`

```cpp
std::size_t atlas::jobs::job_statistics::waiting
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/jobs/include/atlas/jobs/job_system.hpp#L108)

Accepted tasks awaiting prerequisites, descendants or cleanup.

<a name="structatlas_1_1jobs_1_1job__statistics_1a8e0a39b1dd8b8aa8f73d9ce3a2665576"></a>

### `failed`

```cpp
std::size_t atlas::jobs::job_statistics::failed
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/jobs/include/atlas/jobs/job_system.hpp#L110)

Lifetime real-failure outcomes, including parents inheriting descendant failures.

<a name="structatlas_1_1jobs_1_1job__statistics_1a57e92fdf9d4371688774a13f2d6b6f1d"></a>

### `skipped`

```cpp
std::size_t atlas::jobs::job_statistics::skipped
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/jobs/include/atlas/jobs/job_system.hpp#L112)

Bodies suppressed by unsuccessful prerequisites.

<a name="structatlas_1_1jobs_1_1job__statistics_1a833bd3901e74ebd02a308e69878643b6"></a>

### `callbacks_dispatched_by_priority`

```cpp
std::array<std::size_t, 3> atlas::jobs::job_statistics::callbacks_dispatched_by_priority
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/jobs/include/atlas/jobs/job_system.hpp#L114)

Origin-affine callback dispatch totals indexed by priority class.

<a name="structatlas_1_1jobs_1_1job__statistics_1a145fafd0d2e2f37df44bebb38337d813"></a>

### `caller_dispatched`

```cpp
std::size_t atlas::jobs::job_statistics::caller_dispatched
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/jobs/include/atlas/jobs/job_system.hpp#L116)

Notifications executed by coordinator threads rather than workers.

<a name="structatlas_1_1jobs_1_1job__statistics_1ad4cd1a2b1376443a2a36e2b5fc2caa3d"></a>

### `cancelled`

```cpp
std::size_t atlas::jobs::job_statistics::cancelled
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/jobs/include/atlas/jobs/job_system.hpp#L118)

Lifetime cooperative cancellation outcomes, including joined cancelled children.

<a name="structatlas_1_1jobs_1_1job__statistics_1a3d77a7afe2eec4279501c29e7fb01ee2"></a>

### `queued_by_priority`

```cpp
std::array<std::size_t, 3> atlas::jobs::job_statistics::queued_by_priority
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/jobs/include/atlas/jobs/job_system.hpp#L120)

Ready task counts indexed by high/normal/background priority.

<a name="structatlas_1_1jobs_1_1job__statistics_1a2e9fe7ba4ee7ecda700aad6b2486320a"></a>

### `dispatched_by_priority`

```cpp
std::array<std::size_t, 3> atlas::jobs::job_statistics::dispatched_by_priority
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/jobs/include/atlas/jobs/job_system.hpp#L122)

Observed dispatch totals indexed by high/normal/background priority.

<a name="structatlas_1_1jobs_1_1job__statistics_1a07c2d3cbc3ade64b60cc4683b08bc7f1"></a>

### `admission_capacity`

```cpp
std::size_t atlas::jobs::job_statistics::admission_capacity
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/jobs/include/atlas/jobs/job_system.hpp#L124)

Immutable configured record limit; all admission fields are zero when disabled.

<a name="structatlas_1_1jobs_1_1job__statistics_1ac6762ad94d9ddcd9bca2ac6112c992bd"></a>

### `admission_records`

```cpp
std::size_t atlas::jobs::job_statistics::admission_records
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/jobs/include/atlas/jobs/job_system.hpp#L127)

Currently reserved preparation, execution, cleanup, result and dependency records. Includes retained terminal results; it is not an unfinished-task count.

<a name="structatlas_1_1jobs_1_1job__statistics_1a563b3ef4348e5f5fa0817c5875860d60"></a>

### `admission_peak`

```cpp
std::size_t atlas::jobs::job_statistics::admission_peak
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/jobs/include/atlas/jobs/job_system.hpp#L130)

High-water reserved records, never exceeding configured capacity. Includes successful reservations whose later preparation/validation fails.

<a name="structatlas_1_1jobs_1_1job__statistics_1adad844d78fd61c5867565fb0313d09d8"></a>

### `admission_rejected`

```cpp
std::size_t atlas::jobs::job_statistics::admission_rejected
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/jobs/include/atlas/jobs/job_system.hpp#L133)

Lifetime requests whose entire record reservation did not fit. Excludes later validation, allocation and shutdown failures after reservation succeeds.

