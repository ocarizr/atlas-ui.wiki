# atlas::jobs::range_policy

[Library index](library-jobs)

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/jobs/include/atlas/jobs/job_policy.hpp#L25)

Caller-tuned range policy without online calibration or element-count heuristics.

## Public Attrib

<a name="structatlas_1_1jobs_1_1range__policy_1a57f94b15bf9acdafd6363e684e0191d5"></a>

### `grain`

```cpp
std::size_t atlas::jobs::range_policy::grain
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/jobs/include/atlas/jobs/job_policy.hpp#L28)

Positive maximum callback span size, preserved by every execution mode.

<a name="structatlas_1_1jobs_1_1range__policy_1a861c91fc1a43f1b6d63ea75acef71f0a"></a>

### `execution`

```cpp
range_execution atlas::jobs::range_policy::execution {range_execution::chunks}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/jobs/include/atlas/jobs/job_policy.hpp#L30)

Legacy chunk fan-out by default; explicitly select single_task to avoid it.

