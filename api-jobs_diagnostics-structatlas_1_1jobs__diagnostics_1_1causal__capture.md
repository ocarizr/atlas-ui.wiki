# atlas::jobs_diagnostics::causal_capture

[Library index](library-jobs_diagnostics)

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/jobs_diagnostics/include/atlas/jobs_diagnostics/causal_trace.hpp#L19)

Borrow one immutable snapshot and assign application-owned batch/frame provenance.

## Public Attrib

<a name="structatlas_1_1jobs__diagnostics_1_1causal__capture_1added31a79395e5dda46561d407027522"></a>

### `report`

```cpp
const jobs::job_trace_report& atlas::jobs_diagnostics::causal_capture::report
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/jobs_diagnostics/include/atlas/jobs_diagnostics/causal_trace.hpp#L21)

Snapshot must outlive synchronous export.

<a name="structatlas_1_1jobs__diagnostics_1_1causal__capture_1a908ff6c6c3abe47a2d4a5fb184be79ca"></a>

### `batch_id`

```cpp
std::uint64_t atlas::jobs_diagnostics::causal_capture::batch_id {0}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/jobs_diagnostics/include/atlas/jobs_diagnostics/causal_trace.hpp#L22)

Optional caller correlation; zero means unspecified.

