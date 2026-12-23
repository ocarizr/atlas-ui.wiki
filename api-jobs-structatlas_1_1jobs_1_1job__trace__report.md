# atlas::jobs::job_trace_report

[Library index](library-jobs)

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/jobs/include/atlas/jobs/job_trace.hpp#L90)

Owning bounded trace snapshot with explicit pending and dropped counts.

## Public Attrib

<a name="structatlas_1_1jobs_1_1job__trace__report_1a156f4e87888b62371eb03752a5a30866"></a>

### `enabled`

```cpp
bool atlas::jobs::job_trace_report::enabled
```

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/jobs/include/atlas/jobs/job_trace.hpp#L93)

Whether bounded direct-task recording is enabled.

<a name="structatlas_1_1jobs_1_1job__trace__report_1ae88b9f97b38c96cbef85469697ad265d"></a>

### `worker_count`

```cpp
std::size_t atlas::jobs::job_trace_report::worker_count
```

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/jobs/include/atlas/jobs/job_trace.hpp#L95)

Configured persistent worker count; must be positive.

<a name="structatlas_1_1jobs_1_1job__trace__report_1a0a340a2eadd46384558c30771beae0ea"></a>

### `dropped`

```cpp
std::size_t atlas::jobs::job_trace_report::dropped
```

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/jobs/include/atlas/jobs/job_trace.hpp#L97)

Direct tasks excluded because trace capacity was exhausted.

<a name="structatlas_1_1jobs_1_1job__trace__report_1a8bd442e1462a03e8581c2e89eb3d7e91"></a>

### `pending`

```cpp
std::size_t atlas::jobs::job_trace_report::pending
```

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/jobs/include/atlas/jobs/job_trace.hpp#L99)

Admitted trace records not yet terminal when this snapshot was copied.

<a name="structatlas_1_1jobs_1_1job__trace__report_1adcbd797a3dec07b3c916dedef8d340b0"></a>

### `tasks`

```cpp
std::vector<task_trace> atlas::jobs::job_trace_report::tasks
```

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/jobs/include/atlas/jobs/job_trace.hpp#L101)

Owned bounded direct-task trace records.

<a name="structatlas_1_1jobs_1_1job__trace__report_1a535c2fe4134666f1afdda3a45de21bd7"></a>

### `runtime_id`

```cpp
std::uint64_t atlas::jobs::job_trace_report::runtime_id {0}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/jobs/include/atlas/jobs/job_trace.hpp#L103)

Process-local runtime identity, unique until process exit; task IDs are local to it.

<a name="structatlas_1_1jobs_1_1job__trace__report_1ab9d37ed6013cba537784984963c39fdc"></a>

### `epoch`

```cpp
std::chrono::steady_clock::time_point atlas::jobs::job_trace_report::epoch {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/jobs/include/atlas/jobs/job_trace.hpp#L106)

Steady-clock origin allowing captures from multiple live runtimes to share a timeline.

<a name="structatlas_1_1jobs_1_1job__trace__report_1afd49d8813c5f47d04523745c4b5ef61a"></a>

### `runtime_record_bytes`

```cpp
std::size_t atlas::jobs::job_trace_report::runtime_record_bytes {0}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/jobs/include/atlas/jobs/job_trace.hpp#L109)

Source runtime's reserved record-vector bytes at snapshot time, excluding labels/edges.

