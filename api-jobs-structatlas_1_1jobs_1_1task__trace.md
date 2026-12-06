# atlas::jobs::task_trace

[Library index](library-jobs)

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/jobs/include/atlas/jobs/job_trace.hpp#L48)

Bounded direct-task record with runtime-local IDs and observational timing.

## Public Attrib

<a name="structatlas_1_1jobs_1_1task__trace_1af7f37b7f44f5b92c97d19d05aebdf971"></a>

### `id`

```cpp
std::uint64_t atlas::jobs::task_trace::id {0}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/jobs/include/atlas/jobs/job_trace.hpp#L51)

Runtime-local task identity used for diagnostic correlation.

<a name="structatlas_1_1jobs_1_1task__trace_1af4facd637ad5577a0970498d3e67b560"></a>

### `parent_id`

```cpp
std::uint64_t atlas::jobs::task_trace::parent_id {0}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/jobs/include/atlas/jobs/job_trace.hpp#L53)

Runtime-local parent identity; zero denotes an independent root.

<a name="structatlas_1_1jobs_1_1task__trace_1a7f1954d24846ed2c541bab607b80b601"></a>

### `dispatch_index`

```cpp
std::uint64_t atlas::jobs::task_trace::dispatch_index {0}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/jobs/include/atlas/jobs/job_trace.hpp#L55)

Monotonic runtime-local dispatch order for observational scheduling diagnostics.

<a name="structatlas_1_1jobs_1_1task__trace_1a01d7f2269d1bc7b877e65d743ef34852"></a>

### `priority`

```cpp
job_priority atlas::jobs::task_trace::priority {job_priority::normal}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/jobs/include/atlas/jobs/job_trace.hpp#L57)

Effective weighted dispatch class; it does not imply callback preemption.

<a name="structatlas_1_1jobs_1_1task__trace_1a94d7ca0d224c361084f7a69a82ac7bb5"></a>

### `name`

```cpp
std::string atlas::jobs::task_trace::name
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/jobs/include/atlas/jobs/job_trace.hpp#L59)

Owned diagnostic task name copied into the snapshot.

<a name="structatlas_1_1jobs_1_1task__trace_1a7c376d6fe386baab76613f9fd4ac53ba"></a>

### `category`

```cpp
std::string atlas::jobs::task_trace::category
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/jobs/include/atlas/jobs/job_trace.hpp#L61)

Owned diagnostic category; categories do not select priority.

<a name="structatlas_1_1jobs_1_1task__trace_1ad61031d0d62b8a73f21b15548bf9b974"></a>

### `prerequisites`

```cpp
std::vector<std::uint64_t> atlas::jobs::task_trace::prerequisites
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/jobs/include/atlas/jobs/job_trace.hpp#L63)

Runtime-local prerequisite IDs that gate ready publication.

<a name="structatlas_1_1jobs_1_1task__trace_1ab2e293a8fe7595a7f7da2202280740b7"></a>

### `worker_index`

```cpp
std::size_t atlas::jobs::task_trace::worker_index {0}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/jobs/include/atlas/jobs/job_trace.hpp#L65)

Original worker slot used for execution attribution.

<a name="structatlas_1_1jobs_1_1task__trace_1af9dbe0827fc664c04c4c7b3e7fcf4eeb"></a>

### `caller_thread`

```cpp
bool atlas::jobs::task_trace::caller_thread {false}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/jobs/include/atlas/jobs/job_trace.hpp#L67)

Whether the callback executed through its caller-owned notification queue.

<a name="structatlas_1_1jobs_1_1task__trace_1aae6f2d1f06ffd5e445e1bf02d8cdfa08"></a>

### `affinity_bound`

```cpp
bool atlas::jobs::task_trace::affinity_bound {false}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/jobs/include/atlas/jobs/job_trace.hpp#L69)

Whether notification ownership pins delivery to its submitting thread/worker.

<a name="structatlas_1_1jobs_1_1task__trace_1a5d230a1c78a61373cae3a2f888a63d9c"></a>

### `status`

```cpp
job_status atlas::jobs::task_trace::status {job_status::pending}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/jobs/include/atlas/jobs/job_trace.hpp#L71)

Observed task state; suppressed bodies did not execute user work.

<a name="structatlas_1_1jobs_1_1task__trace_1a26d1b79bf0c9c425578053e086cb1098"></a>

### `submitted`

```cpp
std::chrono::nanoseconds atlas::jobs::task_trace::submitted {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/jobs/include/atlas/jobs/job_trace.hpp#L73)

Nanoseconds from runtime creation to task admission.

<a name="structatlas_1_1jobs_1_1task__trace_1a4eb60d4b8d654968ca8055be702b08c9"></a>

### `started`

```cpp
std::chrono::nanoseconds atlas::jobs::task_trace::started {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/jobs/include/atlas/jobs/job_trace.hpp#L75)

Nanoseconds from runtime creation to callback dispatch/start.

<a name="structatlas_1_1jobs_1_1task__trace_1a2481228c216acf1ce6a15d983cbb90ad"></a>

### `body_finished`

```cpp
std::chrono::nanoseconds atlas::jobs::task_trace::body_finished {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/jobs/include/atlas/jobs/job_trace.hpp#L77)

Nanoseconds from runtime creation to body return, before descendant joins.

<a name="structatlas_1_1jobs_1_1task__trace_1a3534f16526ee642eb3f0aaa07e2684e6"></a>

### `completed`

```cpp
std::chrono::nanoseconds atlas::jobs::task_trace::completed {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/jobs/include/atlas/jobs/job_trace.hpp#L79)

Nanoseconds from runtime creation to terminal scoped completion.

<a name="structatlas_1_1jobs_1_1task__trace_1a7035ea6e5f5bea735dfa33c6f8498e27"></a>

### `scratch`

```cpp
scratch_statistics atlas::jobs::task_trace::scratch
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/jobs/include/atlas/jobs/job_trace.hpp#L81)

Terminal scratch statistics retained after task storage reclamation.

<a name="structatlas_1_1jobs_1_1task__trace_1a2b325c591229ec994e700ddd2d99681d"></a>

### `queued`

```cpp
std::chrono::nanoseconds atlas::jobs::task_trace::queued {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/jobs/include/atlas/jobs/job_trace.hpp#L84)

Nanoseconds from runtime creation to ready publication; appended for source compatibility.

<a name="structatlas_1_1jobs_1_1task__trace_1a90e56ce7dbe4c001589dc73cbc203eb6"></a>

### `body_executed`

```cpp
bool atlas::jobs::task_trace::body_executed {false}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/jobs/include/atlas/jobs/job_trace.hpp#L86)

False for suppressed callbacks; scheduler dispatch/cleanup is not useful CPU work.

