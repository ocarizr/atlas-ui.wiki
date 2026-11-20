# atlas::renderer_jobs::executor

[Library index](library-renderer_jobs)

[Source](https://github.com/ocarizr/atlas-ui/blob/b3418d1606cc0e6f01b64ba2b0794787d298d748/libs/renderer_jobs/include/atlas/renderer_jobs/executor.hpp#L12)

Borrow an existing pool; never create workers or submit graphics queues here.

## Public Func

<a name="classatlas_1_1renderer__jobs_1_1executor_1a21201fa3e5c1ba72f2132202371dcac5"></a>

### `executor`

```cpp
atlas::renderer_jobs::executor::executor(jobs::job_dispatcher dispatcher)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3418d1606cc0e6f01b64ba2b0794787d298d748/libs/renderer_jobs/include/atlas/renderer_jobs/executor.hpp#L15)

Retain a non-owning dispatcher view and its options.

<a name="classatlas_1_1renderer__jobs_1_1executor_1a5bcf60ddbf47cd799ae8497bf0eb3757"></a>

### `execute`

```cpp
void atlas::renderer_jobs::executor::execute(std::span< renderer::recording_task *const > tasks) override
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3418d1606cc0e6f01b64ba2b0794787d298d748/libs/renderer_jobs/include/atlas/renderer_jobs/executor.hpp#L17)

Join every accepted child even on recording failure/cancellation.

