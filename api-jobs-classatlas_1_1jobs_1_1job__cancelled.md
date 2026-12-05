# atlas::jobs::job_cancelled

[Library index](library-jobs)

[Source](https://github.com/ocarizr/atlas-ui/blob/5088eba6ce7e46bc182766ef033cd6c0fc92f5d7/libs/jobs/include/atlas/jobs/job_policy.hpp#L49)

Exception used as the original cause of a cooperatively cancelled task.

## Public Func

<a name="classatlas_1_1jobs_1_1job__cancelled_1a751a6593ab41306354c775875d041adb"></a>

### `what`

```cpp
const char * atlas::jobs::job_cancelled::what() const noexcept override
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5088eba6ce7e46bc182766ef033cd6c0fc92f5d7/libs/jobs/include/atlas/jobs/job_policy.hpp#L53)

Return the stable textual description of cooperative job cancellation.

