# atlas::jobs::duration_distribution

[Library index](library-jobs)

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/jobs/include/atlas/jobs/scheduler_profile.hpp#L29)

Fixed log2 nanosecond histogram: bucket 0 covers 0..1, bucket n covers 2^n..2^(n+1)-1.

## Public Attrib

<a name="structatlas_1_1jobs_1_1duration__distribution_1a5089e58a1aaba7513017928d03314802"></a>

### `count`

```cpp
std::uint64_t atlas::jobs::duration_distribution::count {0}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/jobs/include/atlas/jobs/scheduler_profile.hpp#L31)

Number of observations, including zero-duration intervals.

<a name="structatlas_1_1jobs_1_1duration__distribution_1a1ec2025e55d021f8d9f780ec28ab2c7d"></a>

### `total_ns`

```cpp
std::uint64_t atlas::jobs::duration_distribution::total_ns {0}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/jobs/include/atlas/jobs/scheduler_profile.hpp#L32)

Sum of observed wall durations; may overlap other metrics.

<a name="structatlas_1_1jobs_1_1duration__distribution_1a581f29715510c512391db5e71806d58f"></a>

### `maximum_ns`

```cpp
std::uint64_t atlas::jobs::duration_distribution::maximum_ns {0}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/jobs/include/atlas/jobs/scheduler_profile.hpp#L33)

Largest observed interval.

<a name="structatlas_1_1jobs_1_1duration__distribution_1adb5df1cb8f24b0e1d7f801ae0fe4fef4"></a>

### `buckets`

```cpp
std::array<std::uint64_t, 64> atlas::jobs::duration_distribution::buckets {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/jobs/include/atlas/jobs/scheduler_profile.hpp#L34)

Bounded counts; percentiles are bucket intervals.

