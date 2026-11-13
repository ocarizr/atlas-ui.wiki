# atlas::jobs::job_options

[Library index](library-jobs)

[Source](https://github.com/ocarizr/atlas-ui/blob/9325f2c0898d14a87f821e8d4812d736b5bb3118/libs/jobs/include/atlas/jobs/job_policy.hpp#L26)

Scheduling class and cooperative stop token inherited by attached child scopes.

## Public Attrib

<a name="structatlas_1_1jobs_1_1job__options_1afb8d8d947e3e40091256d48701cb1c91"></a>

### `priority`

```cpp
job_priority atlas::jobs::job_options::priority {job_priority::normal}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9325f2c0898d14a87f821e8d4812d736b5bb3118/libs/jobs/include/atlas/jobs/job_policy.hpp#L29)

Explicit weighted scheduling class inherited by attached children.

<a name="structatlas_1_1jobs_1_1job__options_1a54ba8181bb9e3ef1712c6ece681eb3a4"></a>

### `cancellation`

```cpp
std::stop_token atlas::jobs::job_options::cancellation {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9325f2c0898d14a87f821e8d4812d736b5bb3118/libs/jobs/include/atlas/jobs/job_policy.hpp#L31)

Cooperative stop token; running bodies must explicitly check it.

