# atlas::jobs::job_cancelled

[Library index](library-jobs)

[Source](https://github.com/ocarizr/atlas-ui/blob/801c6e5833015b6fc776b0da58775568d18abeeb/libs/jobs/include/atlas/jobs/job_policy.hpp#L35)

Exception used as the original cause of a cooperatively cancelled task.

## Public Func

<a name="classatlas_1_1jobs_1_1job__cancelled_1a751a6593ab41306354c775875d041adb"></a>

### `what`

```cpp
const char * atlas::jobs::job_cancelled::what() const noexcept override
```

[Source](https://github.com/ocarizr/atlas-ui/blob/801c6e5833015b6fc776b0da58775568d18abeeb/libs/jobs/include/atlas/jobs/job_policy.hpp#L39)

Return the stable textual description of cooperative job cancellation.

