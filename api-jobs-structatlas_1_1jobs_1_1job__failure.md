# atlas::jobs::job_failure

[Library index](library-jobs)

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/jobs/include/atlas/jobs/job_result.hpp#L29)

Numeric cause copied without allocating or retaining a callback.

## Public Attrib

<a name="structatlas_1_1jobs_1_1job__failure_1a2cdeb1dca69976ac828b768237870a0d"></a>

### `code`

```cpp
job_errc atlas::jobs::job_failure::code
```

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/jobs/include/atlas/jobs/job_result.hpp#L31)

Failure category.

<a name="structatlas_1_1jobs_1_1job__failure_1a68a8465a95f39a9068cd77d7ffa5d6a0"></a>

### `detail`

```cpp
std::uint32_t atlas::jobs::job_failure::detail {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/jobs/include/atlas/jobs/job_result.hpp#L32)

Domain-specific detail supplied by the callback.

<a name="structatlas_1_1jobs_1_1job__failure_1afc354927354929e9bae8d4d41d1d49a6"></a>

### `origin`

```cpp
std::uint64_t atlas::jobs::job_failure::origin {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/jobs/include/atlas/jobs/job_result.hpp#L33)

Scheduler-assigned task ID or one-based graph node ID.

