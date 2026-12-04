# atlas::jobs::job_system

[Library index](library-jobs)

[Source](https://github.com/ocarizr/atlas-ui/blob/d1d199c609108bded2cb309ae98bcd42dc7276f5/libs/jobs/include/atlas/jobs/job_system.hpp#L134)

Jobs must not call wait, wait_idle, shutdown, or destroy a scheduler.

## Public Func

<a name="classatlas_1_1jobs_1_1job__system_1aceabb6688cbdb6e202abe79ec637fa8b"></a>

### `job_system`

```cpp
atlas::jobs::job_system::job_system(std::size_t worker_count, job_sanitizer_options sanitizer={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d1d199c609108bded2cb309ae98bcd42dc7276f5/libs/jobs/include/atlas/jobs/job_system.hpp#L142)

Create the configured persistent pool; invalid worker counts/options are rejected before use.

- **worker_count**: Positive number of persistent CPU workers.

- **sanitizer**: Optional declared-access checking configuration.

<a name="classatlas_1_1jobs_1_1job__system_1a876a31507e1751730f9dfb5fded55767"></a>

### `job_system`

```cpp
atlas::jobs::job_system::job_system(job_system_options options)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d1d199c609108bded2cb309ae98bcd42dc7276f5/libs/jobs/include/atlas/jobs/job_system.hpp#L147)

Create the configured persistent pool; invalid worker counts/options are rejected before use.

- **options**: Explicit validated configuration/policy for this instance.

<a name="classatlas_1_1jobs_1_1job__system_1adf2ddb5a604ec94502d6d3e641bb2ffe"></a>

### `~job_system`

```cpp
atlas::jobs::job_system::~job_system()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d1d199c609108bded2cb309ae98bcd42dc7276f5/libs/jobs/include/atlas/jobs/job_system.hpp#L150)

Drain accepted work and release persistent resources; callers must obey the enclosing coordinator/lifetime contract.

<a name="classatlas_1_1jobs_1_1job__system_1ad904f92438b65666e05888327b66b014"></a>

### `job_system`

```cpp
atlas::jobs::job_system::job_system(const job_system &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d1d199c609108bded2cb309ae98bcd42dc7276f5/libs/jobs/include/atlas/jobs/job_system.hpp#L152)

Disable copying to preserve unique worker-pool lifecycle ownership.

<a name="classatlas_1_1jobs_1_1job__system_1a0b24e6110ad698077bf99e76997864ae"></a>

### `operator=`

```cpp
job_system & atlas::jobs::job_system::operator=(const job_system &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d1d199c609108bded2cb309ae98bcd42dc7276f5/libs/jobs/include/atlas/jobs/job_system.hpp#L154)

Disable copy construction/assignment to preserve unique lifecycle ownership.

<a name="classatlas_1_1jobs_1_1job__system_1a9297b95e4757408211a94b144975ff06"></a>

### `job_system`

```cpp
atlas::jobs::job_system::job_system(job_system &&)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d1d199c609108bded2cb309ae98bcd42dc7276f5/libs/jobs/include/atlas/jobs/job_system.hpp#L156)

Disable moving; lifecycle ownership stays with the constructed instance.

<a name="classatlas_1_1jobs_1_1job__system_1a2c4c6cde122f8317c4ec2242a2f4c0d8"></a>

### `operator=`

```cpp
job_system & atlas::jobs::job_system::operator=(job_system &&)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d1d199c609108bded2cb309ae98bcd42dc7276f5/libs/jobs/include/atlas/jobs/job_system.hpp#L158)

Disable move construction/assignment to preserve unique lifecycle ownership.

<a name="classatlas_1_1jobs_1_1job__system_1af28b970c2e2869e54cd9346fb159a917"></a>

### `submit`

```cpp
job_handle atlas::jobs::job_system::submit(std::function< void()> job)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d1d199c609108bded2cb309ae98bcd42dc7276f5/libs/jobs/include/atlas/jobs/job_system.hpp#L165)

Admit a legacy independent callback and retain its completion result for coordinator observation.

- **job**: Nonempty callback; legacy callbacks may own captures and have no job context.


- **job_capacity_exceeded**: One result/task record does not fit; no callback is published.

<a name="classatlas_1_1jobs_1_1job__system_1a6031ed4d5a05894b4542fdf45003aa80"></a>

### `dispatcher`

```cpp
job_dispatcher atlas::jobs::job_system::dispatcher() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d1d199c609108bded2cb309ae98bcd42dc7276f5/libs/jobs/include/atlas/jobs/job_system.hpp#L167)

Return a non-owning client of the existing pool without creating worker threads.

<a name="classatlas_1_1jobs_1_1job__system_1a86e0dd0b1b54cafd37822f4ca9f06d82"></a>

### `submit_graph`

```cpp
graph_handle atlas::jobs::job_system::submit_graph(const job_graph &graph)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d1d199c609108bded2cb309ae98bcd42dc7276f5/libs/jobs/include/atlas/jobs/job_system.hpp#L171)

Reserve, validate and snapshot the entire graph before publishing any work.

- **graph**: Coordinator-built topology; builder storage is outside the admission budget.


- **job_capacity_exceeded**: The complete snapshot reservation does not fit.

<a name="classatlas_1_1jobs_1_1job__system_1a7ca33e1fc9b87fa698d0847cd1a5312e"></a>

### `wait`

```cpp
void atlas::jobs::job_system::wait(const job_handle &job) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d1d199c609108bded2cb309ae98bcd42dc7276f5/libs/jobs/include/atlas/jobs/job_system.hpp#L175)

Wait only from a coordinator, publish task effects and rethrow the recorded failure.

- **job**: Handle/ID belonging to this runtime or graph builder.

<a name="classatlas_1_1jobs_1_1job__system_1a7f8afe67a10f47098b4436149b10bbaa"></a>

### `wait`

```cpp
void atlas::jobs::job_system::wait(const graph_handle &graph) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d1d199c609108bded2cb309ae98bcd42dc7276f5/libs/jobs/include/atlas/jobs/job_system.hpp#L179)

Wait only from a coordinator, publish task effects and rethrow the recorded failure.

- **graph**: Coordinator-built topology snapshotted before work publication.

<a name="classatlas_1_1jobs_1_1job__system_1a54626039a3fff64ff033c8d4b2560e1b"></a>

### `wait_idle`

```cpp
void atlas::jobs::job_system::wait_idle() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d1d199c609108bded2cb309ae98bcd42dc7276f5/libs/jobs/include/atlas/jobs/job_system.hpp#L184)

Wait for accepted work and observer delivery to drain; concurrent producers may submit afterward. Bounded mode also drains dispatch storage cleanup. Retained result/marker owners can still hold admission records; idle does not guarantee capacity for another submission.

<a name="classatlas_1_1jobs_1_1job__system_1aefacb55cd8d6dbcd9353cb357731b2ac"></a>

### `dispatch_callbacks`

```cpp
std::size_t atlas::jobs::job_system::dispatch_callbacks(std::size_t limit=std::numeric_limits< std::size_t >::max())
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d1d199c609108bded2cb309ae98bcd42dc7276f5/libs/jobs/include/atlas/jobs/job_system.hpp#L188)

Deliver up to the requested number of this coordinator's queued notifications.

- **limit**: Maximum caller notifications to execute in this pump operation.

<a name="classatlas_1_1jobs_1_1job__system_1ab609b41c0471b6645682a8adfaf4868c"></a>

### `shutdown`

```cpp
void atlas::jobs::job_system::shutdown()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d1d199c609108bded2cb309ae98bcd42dc7276f5/libs/jobs/include/atlas/jobs/job_system.hpp#L193)

Stop accepting new roots, drain accepted work and join owned workers; never call from a job. Accepted contexts can still submit children subject to the shared admission limit. Retained handles remain valid and can keep their reservations after shutdown returns.

<a name="classatlas_1_1jobs_1_1job__system_1adaf4f94d0983c31e59d9f9b199089eb8"></a>

### `statistics`

```cpp
job_statistics atlas::jobs::job_system::statistics() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d1d199c609108bded2cb309ae98bcd42dc7276f5/libs/jobs/include/atlas/jobs/job_system.hpp#L195)

Return an observational snapshot of this instance's counters without resetting them.

<a name="classatlas_1_1jobs_1_1job__system_1a1f1d3246ec4944c85cd572063fda0281"></a>

### `sanitizer_report`

```cpp
job_sanitizer_report atlas::jobs::job_system::sanitizer_report() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d1d199c609108bded2cb309ae98bcd42dc7276f5/libs/jobs/include/atlas/jobs/job_system.hpp#L197)

Copy bounded declared-access diagnostics, including dropped-report counts.

<a name="classatlas_1_1jobs_1_1job__system_1a0b15ad8d735a867b83797a838db6019f"></a>

### `trace_report`

```cpp
job_trace_report atlas::jobs::job_system::trace_report() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d1d199c609108bded2cb309ae98bcd42dc7276f5/libs/jobs/include/atlas/jobs/job_system.hpp#L200)

Copy the bounded incremental-task trace; pending or dropped entries indicate an incomplete capture.

