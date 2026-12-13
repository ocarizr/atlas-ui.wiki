# atlas::renderer_jobs::executor

[Library index](library-renderer_jobs)

[Source](https://github.com/ocarizr/atlas-ui/blob/78f376db5e30eb15215b9666e39a8d1cb600a8a7/libs/renderer_jobs/include/atlas/renderer_jobs/executor.hpp#L12)

Borrow an existing pool; never create workers or submit graphics queues here.

## Public Func

<a name="classatlas_1_1renderer__jobs_1_1executor_1a337c882f97188799544d19325d980f82"></a>

### `executor`

```cpp
atlas::renderer_jobs::executor::executor(jobs::job_dispatcher dispatcher, jobs::range_policy policy={1})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/78f376db5e30eb15215b9666e39a8d1cb600a8a7/libs/renderer_jobs/include/atlas/renderer_jobs/executor.hpp#L15)

Borrow workers and retain explicit policy.

<a name="classatlas_1_1renderer__jobs_1_1executor_1a5bcf60ddbf47cd799ae8497bf0eb3757"></a>

### `execute`

```cpp
void atlas::renderer_jobs::executor::execute(std::span< renderer::recording_task *const > tasks) override
```

[Source](https://github.com/ocarizr/atlas-ui/blob/78f376db5e30eb15215b9666e39a8d1cb600a8a7/libs/renderer_jobs/include/atlas/renderer_jobs/executor.hpp#L18)

Join every accepted child even on recording failure/cancellation.

