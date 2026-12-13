# atlas::jobs::detail::range_chunk

[Library index](library-jobs)

```cpp
template <typename T, typename Function>
struct atlas::jobs::detail::range_chunk
```

[Source](https://github.com/ocarizr/atlas-ui/blob/08b97cdc16491ed4afc724ad82df3592e14eb799/libs/jobs/include/atlas/jobs/detail/range_jobs.hpp#L11)

One disjoint borrowed span chunk and its copied capture-free range function.

## Public Attrib

<a name="structatlas_1_1jobs_1_1detail_1_1range__chunk_1aea702a687cb5bd8e9d23d6dc8f23f5d2"></a>

### `values`

```cpp
std::span<T> atlas::jobs::detail::range_chunk< T, Function >::values
```

[Source](https://github.com/ocarizr/atlas-ui/blob/08b97cdc16491ed4afc724ad82df3592e14eb799/libs/jobs/include/atlas/jobs/detail/range_jobs.hpp#L14)

Metric/workload storage owned by this scope or borrowed span input where specified.

<a name="structatlas_1_1jobs_1_1detail_1_1range__chunk_1a5192560a88603cabee2135954bdac37f"></a>

### `function`

```cpp
Function atlas::jobs::detail::range_chunk< T, Function >::function
```

[Source](https://github.com/ocarizr/atlas-ui/blob/08b97cdc16491ed4afc724ad82df3592e14eb799/libs/jobs/include/atlas/jobs/detail/range_jobs.hpp#L16)

Capture-free callable retained with its explicit payload.

