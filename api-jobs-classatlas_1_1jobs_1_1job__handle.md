# atlas::jobs::job_handle

[Library index](library-jobs)

[Source](https://github.com/ocarizr/atlas-ui/blob/68692d476ffb6746119abb870a60673f06bfaeed/libs/jobs/include/atlas/jobs/job_system.hpp#L61)

Legacy independent-job completion with weak runtime identity for foreign-handle rejection. Copies share result storage and its admission reservation. Waiting does not release capacity; dropping the last result owner and finishing scheduler cleanup does.

## Public Func

<a name="classatlas_1_1jobs_1_1job__handle_1ad2127ee1a6e457868aaffe37eb770173"></a>

### `job_handle`

```cpp
atlas::jobs::job_handle::job_handle()=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/68692d476ffb6746119abb870a60673f06bfaeed/libs/jobs/include/atlas/jobs/job_system.hpp#L66)

Create an empty legacy handle or retain its shared completion and weak runtime identity.

<a name="classatlas_1_1jobs_1_1job__handle_1ad5cf8fcf1794fd9642a8a0cf3930d05d"></a>

### `job_handle`

```cpp
atlas::jobs::job_handle::job_handle(const job_handle &)=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/68692d476ffb6746119abb870a60673f06bfaeed/libs/jobs/include/atlas/jobs/job_system.hpp#L68)

Share the retained completion and its admission reservation.

<a name="classatlas_1_1jobs_1_1job__handle_1adf665f02f71e56bcadb083addd5ab9f8"></a>

### `job_handle`

```cpp
atlas::jobs::job_handle::job_handle(job_handle &&) noexcept=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/68692d476ffb6746119abb870a60673f06bfaeed/libs/jobs/include/atlas/jobs/job_system.hpp#L70)

Transfer completion ownership without releasing its reservation early.

<a name="classatlas_1_1jobs_1_1job__handle_1a2d9240c5bcaae7b071f8695547835e33"></a>

### `operator=`

```cpp
job_handle & atlas::jobs::job_handle::operator=(job_handle other) noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/68692d476ffb6746119abb870a60673f06bfaeed/libs/jobs/include/atlas/jobs/job_system.hpp#L72)

Replace a handle while keeping old result cleanup charged until destruction.

