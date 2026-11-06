# atlas::jobs::job_system_options

[Library index](library-jobs)

[Source](https://github.com/ocarizr/atlas-ui/blob/488765b5bb0ba2bbb5c7caa49f67e5300267b56e/libs/jobs/include/atlas/jobs/job_system.hpp#L22)

Composition-root worker, scratch, access-checking and optional observation configuration.

## Public Attrib

<a name="structatlas_1_1jobs_1_1job__system__options_1ad989927f34d250ed8200e508cab11ecb"></a>

### `worker_count`

```cpp
std::size_t atlas::jobs::job_system_options::worker_count {1}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/488765b5bb0ba2bbb5c7caa49f67e5300267b56e/libs/jobs/include/atlas/jobs/job_system.hpp#L25)

Configured persistent worker count; must be positive.

<a name="structatlas_1_1jobs_1_1job__system__options_1a0ff805adec5cb4c6f6aee265a65883af"></a>

### `sanitizer`

```cpp
job_sanitizer_options atlas::jobs::job_system_options::sanitizer
```

[Source](https://github.com/ocarizr/atlas-ui/blob/488765b5bb0ba2bbb5c7caa49f67e5300267b56e/libs/jobs/include/atlas/jobs/job_system.hpp#L28)

Declared-access checker configuration/state; disabled checking does not remove basic contracts.

<a name="structatlas_1_1jobs_1_1job__system__options_1a52a4d726f4b54787d1e037a9df679d1a"></a>

### `scratch`

```cpp
scratch_options atlas::jobs::job_system_options::scratch
```

[Source](https://github.com/ocarizr/atlas-ui/blob/488765b5bb0ba2bbb5c7caa49f67e5300267b56e/libs/jobs/include/atlas/jobs/job_system.hpp#L30)

Task-owned temporary resource or its terminal allocation statistics.

<a name="structatlas_1_1jobs_1_1job__system__options_1a89b96d23a5d8852eb3d388abf2fc5ecb"></a>

### `trace_capacity`

```cpp
std::size_t atlas::jobs::job_system_options::trace_capacity {0}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/488765b5bb0ba2bbb5c7caa49f67e5300267b56e/libs/jobs/include/atlas/jobs/job_system.hpp#L32)

Maximum admitted direct-task records; zero disables bounded tracing.

<a name="structatlas_1_1jobs_1_1job__system__options_1a05f484c8d20bda83f54d3fd579c47081"></a>

### `observer`

```cpp
std::shared_ptr<job_observer> atlas::jobs::job_system_options::observer
```

[Source](https://github.com/ocarizr/atlas-ui/blob/488765b5bb0ba2bbb5c7caa49f67e5300267b56e/libs/jobs/include/atlas/jobs/job_system.hpp#L35)

Optional retained terminal observer; source publication precedes delivery, but idle/shutdown drains it.

