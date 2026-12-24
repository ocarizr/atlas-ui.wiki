# atlas::jobs::job_system_options

[Library index](library-jobs)

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/jobs/include/atlas/jobs/job_system.hpp#L23)

Composition-root worker, scratch, admission, access-checking and observation policy.

## Public Attrib

<a name="structatlas_1_1jobs_1_1job__system__options_1ad989927f34d250ed8200e508cab11ecb"></a>

### `worker_count`

```cpp
std::size_t atlas::jobs::job_system_options::worker_count {1}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/jobs/include/atlas/jobs/job_system.hpp#L26)

Configured persistent worker count; must be positive.

<a name="structatlas_1_1jobs_1_1job__system__options_1a0ff805adec5cb4c6f6aee265a65883af"></a>

### `sanitizer`

```cpp
job_sanitizer_options atlas::jobs::job_system_options::sanitizer
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/jobs/include/atlas/jobs/job_system.hpp#L29)

Declared-access checker configuration/state; disabled checking does not remove basic contracts.

<a name="structatlas_1_1jobs_1_1job__system__options_1a52a4d726f4b54787d1e037a9df679d1a"></a>

### `scratch`

```cpp
scratch_options atlas::jobs::job_system_options::scratch
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/jobs/include/atlas/jobs/job_system.hpp#L31)

Per-task scratch block size, byte budget and borrowed upstream allocator.

<a name="structatlas_1_1jobs_1_1job__system__options_1a89b96d23a5d8852eb3d388abf2fc5ecb"></a>

### `trace_capacity`

```cpp
std::size_t atlas::jobs::job_system_options::trace_capacity {0}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/jobs/include/atlas/jobs/job_system.hpp#L34)

Maximum direct-task trace records captured during this runtime; zero disables tracing.

<a name="structatlas_1_1jobs_1_1job__system__options_1a05f484c8d20bda83f54d3fd579c47081"></a>

### `observer`

```cpp
std::shared_ptr<job_observer> atlas::jobs::job_system_options::observer
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/jobs/include/atlas/jobs/job_system.hpp#L37)

Optional retained terminal observer; source publication precedes delivery, but idle/shutdown drains it.

<a name="structatlas_1_1jobs_1_1job__system__options_1a67424836fb4c534e9f95fa1f4c870d43"></a>

### `max_admission_records`

```cpp
std::size_t atlas::jobs::job_system_options::max_admission_records {0}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/jobs/include/atlas/jobs/job_system.hpp#L44)

Shared task/result/dependency record limit; zero preserves unlimited admission.

A direct task costs one record, plus one per supplied prerequisite and one for an attached parent join. Graphs cost max(1, nodes) plus unique edges. All priorities and notification clients share the limit. Reservations survive completion while results or dependency/join markers retain storage. This is not a byte budget for client payloads.

<a name="structatlas_1_1jobs_1_1job__system__options_1a11d13829e3457092bd3fd0903ecab861"></a>

### `profile_scheduler`

```cpp
bool atlas::jobs::job_system_options::profile_scheduler {false}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/jobs/include/atlas/jobs/job_system.hpp#L46)

Intrusive fixed-histogram scheduler attribution; disabled by default.

