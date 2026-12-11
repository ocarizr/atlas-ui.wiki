# atlas::jobs::detail::range_payload

[Library index](library-jobs)

```cpp
template <typename T, typename Function>
struct atlas::jobs::detail::range_payload
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2b8d64a6da7d863a20ef8eee8a1926e50bae4d2d/libs/jobs/include/atlas/jobs/detail/range_jobs.hpp#L42)

Owned range-dispatch metadata retained until all chunks join.

## Public Attrib

<a name="structatlas_1_1jobs_1_1detail_1_1range__payload_1a0a4e8d5bfb1db796545151c42a94b2ff"></a>

### `values`

```cpp
std::span<T> atlas::jobs::detail::range_payload< T, Function >::values
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2b8d64a6da7d863a20ef8eee8a1926e50bae4d2d/libs/jobs/include/atlas/jobs/detail/range_jobs.hpp#L45)

Metric/workload storage owned by this scope or borrowed span input where specified.

<a name="structatlas_1_1jobs_1_1detail_1_1range__payload_1a6e82d36a97f2bf3685eba48d3417ca4d"></a>

### `policy`

```cpp
range_policy atlas::jobs::detail::range_payload< T, Function >::policy
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2b8d64a6da7d863a20ef8eee8a1926e50bae4d2d/libs/jobs/include/atlas/jobs/detail/range_jobs.hpp#L47)

Caller-selected number of elements per dispatched range chunk.

<a name="structatlas_1_1jobs_1_1detail_1_1range__payload_1a2d7b3df2000c7a898ca546035b4634ed"></a>

### `function`

```cpp
Function atlas::jobs::detail::range_payload< T, Function >::function
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2b8d64a6da7d863a20ef8eee8a1926e50bae4d2d/libs/jobs/include/atlas/jobs/detail/range_jobs.hpp#L49)

Capture-free callable retained with its explicit payload.

