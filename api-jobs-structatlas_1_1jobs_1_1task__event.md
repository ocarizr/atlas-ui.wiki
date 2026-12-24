# atlas::jobs::task_event

[Library index](library-jobs)

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/jobs/include/atlas/jobs/job_observer.hpp#L20)

Borrowed immutable terminal metadata delivered after source completion publication.

## Public Attrib

<a name="structatlas_1_1jobs_1_1task__event_1aeac400aff94256ed78d85e52a32cd235"></a>

### `id`

```cpp
std::uint64_t atlas::jobs::task_event::id
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/jobs/include/atlas/jobs/job_observer.hpp#L23)

Runtime-local task identity used for diagnostic correlation.

<a name="structatlas_1_1jobs_1_1task__event_1a5f2ddc9b6c1f6f4972f734bc5481529a"></a>

### `parent_id`

```cpp
std::uint64_t atlas::jobs::task_event::parent_id
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/jobs/include/atlas/jobs/job_observer.hpp#L25)

Runtime-local parent identity; zero identifies an independent root.

<a name="structatlas_1_1jobs_1_1task__event_1aa09e8d961fe79cf19a22ea8efa801f6a"></a>

### `name`

```cpp
std::string_view atlas::jobs::task_event::name
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/jobs/include/atlas/jobs/job_observer.hpp#L27)

Borrowed task name valid only during the observer call.

<a name="structatlas_1_1jobs_1_1task__event_1a0218cf77419276554b5d435f969d175a"></a>

### `category`

```cpp
std::string_view atlas::jobs::task_event::category
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/jobs/include/atlas/jobs/job_observer.hpp#L29)

Borrowed diagnostic category valid only during the observer call.

<a name="structatlas_1_1jobs_1_1task__event_1acbb27afc764085ded6dd26037d2f7771"></a>

### `status`

```cpp
job_status atlas::jobs::task_event::status
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/jobs/include/atlas/jobs/job_observer.hpp#L31)

Immutable terminal source result, already published before observation begins.

<a name="structatlas_1_1jobs_1_1task__event_1a051a253416840c114092f7e24d69414b"></a>

### `priority`

```cpp
job_priority atlas::jobs::task_event::priority
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/jobs/include/atlas/jobs/job_observer.hpp#L33)

Effective weighted dispatch class; it does not imply callback preemption.

<a name="structatlas_1_1jobs_1_1task__event_1a226f405be241459445b4f82eba12e7cf"></a>

### `execution_thread`

```cpp
std::thread::id atlas::jobs::task_event::execution_thread
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/jobs/include/atlas/jobs/job_observer.hpp#L35)

Original callback execution thread, even when another worker finishes its join.

<a name="structatlas_1_1jobs_1_1task__event_1a4f788b2ba52766afd9659a8e5abc6d76"></a>

### `body_executed`

```cpp
bool atlas::jobs::task_event::body_executed
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/jobs/include/atlas/jobs/job_observer.hpp#L37)

False for skipped, undispatched cancelled or abandoned notification bodies.

<a name="structatlas_1_1jobs_1_1task__event_1a2006e71b3baa79c2bd90d7883ad0796b"></a>

### `submitted`

```cpp
std::chrono::steady_clock::time_point atlas::jobs::task_event::submitted
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/jobs/include/atlas/jobs/job_observer.hpp#L39)

Steady-clock admission timestamp used for latency metadata.

<a name="structatlas_1_1jobs_1_1task__event_1ae0b9c795c1bd0969e8d21f9914b6ea45"></a>

### `queued`

```cpp
std::chrono::steady_clock::time_point atlas::jobs::task_event::queued
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/jobs/include/atlas/jobs/job_observer.hpp#L41)

Time the task became eligible for dispatch.

<a name="structatlas_1_1jobs_1_1task__event_1a38fb9904205d318e80d0c331b49662be"></a>

### `started`

```cpp
std::chrono::steady_clock::time_point atlas::jobs::task_event::started
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/jobs/include/atlas/jobs/job_observer.hpp#L43)

Time its body began executing, if dispatched.

<a name="structatlas_1_1jobs_1_1task__event_1ab4ae5f77ea3f185b8966d5ac452d51cc"></a>

### `body_finished`

```cpp
std::chrono::steady_clock::time_point atlas::jobs::task_event::body_finished
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/jobs/include/atlas/jobs/job_observer.hpp#L45)

Time its body returned, before joining any remaining children.

<a name="structatlas_1_1jobs_1_1task__event_1a01e1f2fb459fd0dd982036cc421a2014"></a>

### `completed`

```cpp
std::chrono::steady_clock::time_point atlas::jobs::task_event::completed
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/jobs/include/atlas/jobs/job_observer.hpp#L47)

Time the terminal task result was published.

<a name="structatlas_1_1jobs_1_1task__event_1a7722d6c1b0c9f913c67a905a1b1351c7"></a>

### `exception`

```cpp
std::exception_ptr atlas::jobs::task_event::exception
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/jobs/include/atlas/jobs/job_observer.hpp#L49)

Original immutable failure carried by terminal task observation.

<a name="structatlas_1_1jobs_1_1task__event_1a2dc742b53bf25eeee895605dfc62fdbc"></a>

### `failure`

```cpp
std::optional<job_failure> atlas::jobs::task_event::failure {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/jobs/include/atlas/jobs/job_observer.hpp#L51)

Numeric source cause, independent of legacy exceptions.

