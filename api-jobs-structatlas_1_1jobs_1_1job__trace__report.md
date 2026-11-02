# atlas::jobs::job_trace_report

[Library index](library-jobs)

[Source](https://github.com/ocarizr/atlas-ui/blob/9b6e94ff6d7d84fd6e80e5ebb31c53e4661b88cc/libs/jobs/include/atlas/jobs/job_trace.hpp#L87)

Owning bounded trace snapshot with explicit pending and dropped counts.

## Public Attrib

<a name="structatlas_1_1jobs_1_1job__trace__report_1a156f4e87888b62371eb03752a5a30866"></a>

### `enabled`

```cpp
bool atlas::jobs::job_trace_report::enabled
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9b6e94ff6d7d84fd6e80e5ebb31c53e4661b88cc/libs/jobs/include/atlas/jobs/job_trace.hpp#L90)

Whether this explicitly configured capture/checker is active.

<a name="structatlas_1_1jobs_1_1job__trace__report_1ae88b9f97b38c96cbef85469697ad265d"></a>

### `worker_count`

```cpp
std::size_t atlas::jobs::job_trace_report::worker_count
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9b6e94ff6d7d84fd6e80e5ebb31c53e4661b88cc/libs/jobs/include/atlas/jobs/job_trace.hpp#L92)

Configured persistent worker count; must be positive.

<a name="structatlas_1_1jobs_1_1job__trace__report_1a0a340a2eadd46384558c30771beae0ea"></a>

### `dropped`

```cpp
std::size_t atlas::jobs::job_trace_report::dropped
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9b6e94ff6d7d84fd6e80e5ebb31c53e4661b88cc/libs/jobs/include/atlas/jobs/job_trace.hpp#L94)

Direct tasks excluded because trace capacity was exhausted.

<a name="structatlas_1_1jobs_1_1job__trace__report_1a8bd442e1462a03e8581c2e89eb3d7e91"></a>

### `pending`

```cpp
std::size_t atlas::jobs::job_trace_report::pending
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9b6e94ff6d7d84fd6e80e5ebb31c53e4661b88cc/libs/jobs/include/atlas/jobs/job_trace.hpp#L96)

Admitted trace records not yet terminal when this snapshot was copied.

<a name="structatlas_1_1jobs_1_1job__trace__report_1adcbd797a3dec07b3c916dedef8d340b0"></a>

### `tasks`

```cpp
std::vector<task_trace> atlas::jobs::job_trace_report::tasks
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9b6e94ff6d7d84fd6e80e5ebb31c53e4661b88cc/libs/jobs/include/atlas/jobs/job_trace.hpp#L98)

Owned bounded direct-task trace records.

