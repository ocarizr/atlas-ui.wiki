# atlas::jobs::scratch_statistics

[Library index](library-jobs)

[Source](https://github.com/ocarizr/atlas-ui/blob/0329606b84469bc63b7e1580f8d3f272e27ab5ea/libs/jobs/include/atlas/jobs/job_memory.hpp#L27)

Terminal scratch usage; storage has already been reclaimed when completed handles expose it.

## Public Attrib

<a name="structatlas_1_1jobs_1_1scratch__statistics_1ac054ee683c56bb7fb0f78cd98eb456cf"></a>

### `allocation_calls`

```cpp
std::size_t atlas::jobs::scratch_statistics::allocation_calls {0}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0329606b84469bc63b7e1580f8d3f272e27ab5ea/libs/jobs/include/atlas/jobs/job_memory.hpp#L30)

Successful scratch allocation requests observed in the scope.

<a name="structatlas_1_1jobs_1_1scratch__statistics_1a4da5bb8e4f0216c8b3663744f2344cc1"></a>

### `requested_bytes`

```cpp
std::size_t atlas::jobs::scratch_statistics::requested_bytes {0}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0329606b84469bc63b7e1580f8d3f272e27ab5ea/libs/jobs/include/atlas/jobs/job_memory.hpp#L32)

Requested bytes counted independently of reserved block/storage overhead.

<a name="structatlas_1_1jobs_1_1scratch__statistics_1af75b21c48d87238d0217702d64e9dd80"></a>

### `reserved_bytes`

```cpp
std::size_t atlas::jobs::scratch_statistics::reserved_bytes {0}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0329606b84469bc63b7e1580f8d3f272e27ab5ea/libs/jobs/include/atlas/jobs/job_memory.hpp#L34)

High-water reserved scratch block bytes before bulk reclamation.

<a name="structatlas_1_1jobs_1_1scratch__statistics_1a0b69f5fb36d5b78818f9b2f505aa5010"></a>

### `block_count`

```cpp
std::size_t atlas::jobs::scratch_statistics::block_count {0}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0329606b84469bc63b7e1580f8d3f272e27ab5ea/libs/jobs/include/atlas/jobs/job_memory.hpp#L36)

Number of scratch blocks obtained by the scope.

