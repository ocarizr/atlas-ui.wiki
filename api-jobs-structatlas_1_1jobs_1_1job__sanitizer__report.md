# atlas::jobs::job_sanitizer_report

[Library index](library-jobs)

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/jobs/include/atlas/jobs/job_sanitizer.hpp#L108)

Owning diagnostic snapshot; absent findings do not prove race freedom.

## Public Attrib

<a name="structatlas_1_1jobs_1_1job__sanitizer__report_1a6e8d77d18a6b170ca134c785110248f4"></a>

### `enabled`

```cpp
bool atlas::jobs::job_sanitizer_report::enabled
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/jobs/include/atlas/jobs/job_sanitizer.hpp#L111)

Whether active-scope instrumentation was compiled/enabled for this runtime.

<a name="structatlas_1_1jobs_1_1job__sanitizer__report_1a75224d9ddfa115cb47054d224524b1ba"></a>

### `diagnostics`

```cpp
std::vector<job_diagnostic> atlas::jobs::job_sanitizer_report::diagnostics
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/jobs/include/atlas/jobs/job_sanitizer.hpp#L113)

Owning collection of retained declared-access findings.

<a name="structatlas_1_1jobs_1_1job__sanitizer__report_1a827011008f460ac5e8d5c3969151d58b"></a>

### `dropped`

```cpp
std::size_t atlas::jobs::job_sanitizer_report::dropped
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/jobs/include/atlas/jobs/job_sanitizer.hpp#L115)

Findings discarded after report capacity; conflict rejection still remains active.

