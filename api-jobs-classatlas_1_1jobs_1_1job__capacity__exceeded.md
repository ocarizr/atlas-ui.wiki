# atlas::jobs::job_capacity_exceeded

[Library index](library-jobs)

[Source](https://github.com/ocarizr/atlas-ui/blob/fd31eca2f0b4cce4cbc9eb4d0567be06717c8cd3/libs/jobs/include/atlas/jobs/job_policy.hpp#L37)

Immediate overload result; no work from the rejected submission was published. Earlier accepted children remain joined. If this exception escapes an admitted task body, coordinator waits expose the selected failure through [job_error](api-jobs-namespaceatlas_1_1jobs#task__handle_8hpp_1a676116c9d6bfff5d27ce6a0801dbf70a) rather than throwing it directly.

## Public Func

<a name="classatlas_1_1jobs_1_1job__capacity__exceeded_1af979ca6f0839118aa25c9f378b8c4052"></a>

### `what`

```cpp
const char * atlas::jobs::job_capacity_exceeded::what() const noexcept override
```

[Source](https://github.com/ocarizr/atlas-ui/blob/fd31eca2f0b4cce4cbc9eb4d0567be06717c8cd3/libs/jobs/include/atlas/jobs/job_policy.hpp#L41)

Return the stable admission failure description.

