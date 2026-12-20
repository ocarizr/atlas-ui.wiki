# atlas::jobs::scheduler_profile_report

[Library index](library-jobs)

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/jobs/include/atlas/jobs/scheduler_profile.hpp#L39)

Concurrent diagnostic observations; stop producers and finish shutdown for stable counts. Disabled profiling returns zero counters and distributions with enabled=false.

## Public Attrib

<a name="structatlas_1_1jobs_1_1scheduler__profile__report_1a75575b14535d87f3d7f696c150d4abb4"></a>

### `storage_bytes`

```cpp
std::size_t atlas::jobs::scheduler_profile_report::storage_bytes {0}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/jobs/include/atlas/jobs/scheduler_profile.hpp#L43)

Histogram/counter allocation bytes, excluding pool control fields and allocator overhead.

<a name="structatlas_1_1jobs_1_1scheduler__profile__report_1a244fe1ac2c88595c0f1d7dee3678b24e"></a>

### `enabled`

```cpp
bool atlas::jobs::scheduler_profile_report::enabled {false}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/jobs/include/atlas/jobs/scheduler_profile.hpp#L44)

Whether optional scheduler cost attribution is enabled.

<a name="structatlas_1_1jobs_1_1scheduler__profile__report_1aab6acbfc335ce683b4e8e786f96e9d06"></a>

### `metrics`

```cpp
std::array<duration_distribution, static_cast<std::size_t>(scheduler_metric::count)> atlas::jobs::scheduler_profile_report::metrics {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/jobs/include/atlas/jobs/scheduler_profile.hpp#L46)

Wall distributions in [scheduler_metric](api-jobs-namespaceatlas_1_1jobs#scheduler__profile_8hpp_1a56c7add9c93ef4bf1c9fa0a8c2be367a) order.

<a name="structatlas_1_1jobs_1_1scheduler__profile__report_1a4ea24126437fbe876692287aa0391dd7"></a>

### `notify_one`

```cpp
std::uint64_t atlas::jobs::scheduler_profile_report::notify_one {0}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/jobs/include/atlas/jobs/scheduler_profile.hpp#L47)

Worker-condition notify_one calls, not awakened threads.

<a name="structatlas_1_1jobs_1_1scheduler__profile__report_1af17facd9af9c696e5509c2bfdae67522"></a>

### `notify_all`

```cpp
std::uint64_t atlas::jobs::scheduler_profile_report::notify_all {0}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/jobs/include/atlas/jobs/scheduler_profile.hpp#L48)

Worker-condition broadcasts, excluding stop-token wakes.

<a name="structatlas_1_1jobs_1_1scheduler__profile__report_1afcdc178f2b4912b1213b01b897857a19"></a>

### `worker_parks`

```cpp
std::uint64_t atlas::jobs::scheduler_profile_report::worker_parks {0}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/jobs/include/atlas/jobs/scheduler_profile.hpp#L49)

Initially ineligible wait calls, not an OS parking count.

<a name="structatlas_1_1jobs_1_1scheduler__profile__report_1a1a715ff16f426f174cc076bf01ca5111"></a>

### `worker_wake_checks`

```cpp
std::uint64_t atlas::jobs::scheduler_profile_report::worker_wake_checks {0}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/jobs/include/atlas/jobs/scheduler_profile.hpp#L52)

Eligibility checks after condition-wait reacquisition; excludes predicate-only retries.

<a name="structatlas_1_1jobs_1_1scheduler__profile__report_1ab966584e6a44b507a0a50d88af8c03c1"></a>

### `empty_wake_checks`

```cpp
std::uint64_t atlas::jobs::scheduler_profile_report::empty_wake_checks {0}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/jobs/include/atlas/jobs/scheduler_profile.hpp#L53)

Reevaluations finding no shared or origin-affine work.

<a name="structatlas_1_1jobs_1_1scheduler__profile__report_1a5d59a44af886f252d3c5a56c842fd349"></a>

### `coordinator_notify_all`

```cpp
std::uint64_t atlas::jobs::scheduler_profile_report::coordinator_notify_all {0}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/jobs/include/atlas/jobs/scheduler_profile.hpp#L55)

Coordinator completion/drain/caller-mailbox broadcasts with registered waiters.

<a name="structatlas_1_1jobs_1_1scheduler__profile__report_1ae63c5a93a8e14b1a4caa9e6efb4b8e5c"></a>

### `worker_wait_calls`

```cpp
std::uint64_t atlas::jobs::scheduler_profile_report::worker_wait_calls {0}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/jobs/include/atlas/jobs/scheduler_profile.hpp#L57)

Worker condition-wait invocations, including calls finding work immediately ready.

<a name="structatlas_1_1jobs_1_1scheduler__profile__report_1a73e226fb5e7ce93ce292e11976869cea"></a>

### `coordinator_notify_one`

```cpp
std::uint64_t atlas::jobs::scheduler_profile_report::coordinator_notify_one {0}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/jobs/include/atlas/jobs/scheduler_profile.hpp#L59)

Targeted coordinator condition notify_one calls, not awakened OS threads.

