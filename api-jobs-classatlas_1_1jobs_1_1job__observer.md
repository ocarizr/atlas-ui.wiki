# atlas::jobs::job_observer

[Library index](library-jobs)

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/jobs/include/atlas/jobs/job_observer.hpp#L56)

Borrowed metadata is valid for this call only. Implementations must not throw, block on external work, wait on jobs, or retain borrowed views.

## Public Func

<a name="classatlas_1_1jobs_1_1job__observer_1a303812f26518a1ad353c5961c07cd066"></a>

### `~job_observer`

```cpp
virtual atlas::jobs::job_observer::~job_observer()=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/jobs/include/atlas/jobs/job_observer.hpp#L60)

Release job observer resources and complete its scoped cleanup.

<a name="classatlas_1_1jobs_1_1job__observer_1a5a72204d89c022c752b3db299ad9ab53"></a>

### `completed`

```cpp
virtual void atlas::jobs::job_observer::completed(const task_event &event) noexcept=0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/jobs/include/atlas/jobs/job_observer.hpp#L65)

Observe terminal direct-task metadata; never wait on the scheduler or perform external I/O here.

- **event**: Terminal outcome filter; notification failures never replace source outcomes.

