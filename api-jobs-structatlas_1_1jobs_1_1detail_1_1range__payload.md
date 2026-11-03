# atlas::jobs::detail::range_payload

[Library index](library-jobs)

```cpp
template <typename T, typename Function>
struct atlas::jobs::detail::range_payload
```

[Source](https://github.com/ocarizr/atlas-ui/blob/801c6e5833015b6fc776b0da58775568d18abeeb/libs/jobs/include/atlas/jobs/detail/range_jobs.hpp#L42)

Owned range-dispatch metadata retained until all chunks join.

## Public Attrib

<a name="structatlas_1_1jobs_1_1detail_1_1range__payload_1ab85b4339284eb05df21900090772f2fb"></a>

### `label`

```cpp
job_label atlas::jobs::detail::range_payload< T, Function >::label
```

[Source](https://github.com/ocarizr/atlas-ui/blob/801c6e5833015b6fc776b0da58775568d18abeeb/libs/jobs/include/atlas/jobs/detail/range_jobs.hpp#L45)

Owned diagnostic label used when publishing the task.

<a name="structatlas_1_1jobs_1_1detail_1_1range__payload_1a0a4e8d5bfb1db796545151c42a94b2ff"></a>

### `values`

```cpp
std::span<T> atlas::jobs::detail::range_payload< T, Function >::values
```

[Source](https://github.com/ocarizr/atlas-ui/blob/801c6e5833015b6fc776b0da58775568d18abeeb/libs/jobs/include/atlas/jobs/detail/range_jobs.hpp#L47)

Metric/workload storage owned by this scope or borrowed span input where specified.

<a name="structatlas_1_1jobs_1_1detail_1_1range__payload_1a2f44931031da540b38e68a2a348dff65"></a>

### `grain`

```cpp
std::size_t atlas::jobs::detail::range_payload< T, Function >::grain
```

[Source](https://github.com/ocarizr/atlas-ui/blob/801c6e5833015b6fc776b0da58775568d18abeeb/libs/jobs/include/atlas/jobs/detail/range_jobs.hpp#L49)

Caller-selected number of elements per dispatched range chunk.

<a name="structatlas_1_1jobs_1_1detail_1_1range__payload_1a2d7b3df2000c7a898ca546035b4634ed"></a>

### `function`

```cpp
Function atlas::jobs::detail::range_payload< T, Function >::function
```

[Source](https://github.com/ocarizr/atlas-ui/blob/801c6e5833015b6fc776b0da58775568d18abeeb/libs/jobs/include/atlas/jobs/detail/range_jobs.hpp#L51)

Capture-free callable retained with its explicit payload.

