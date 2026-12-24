# atlas::jobs::graph_error

[Library index](library-jobs)

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/jobs/include/atlas/jobs/job_graph.hpp#L74)

Named execution failure retaining the original exception as its cause.

## Public Func

<a name="classatlas_1_1jobs_1_1graph__error_1ae898d5a43141fefccfa1aea5fc1debc7"></a>

### `graph_error`

```cpp
atlas::jobs::graph_error::graph_error(std::string job_name, const std::exception_ptr &cause)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/jobs/include/atlas/jobs/job_graph.hpp#L81)

Initialize named execution failure retaining the original exception as its cause.

- **job_name**: Diagnostic name associated with the stable failure cause.

- **cause**: Original failure retained without replacing its exception identity.

<a name="classatlas_1_1jobs_1_1graph__error_1a29a74ec340ff7d08a399352f169c13be"></a>

### `graph_error`

```cpp
atlas::jobs::graph_error::graph_error(std::string job_name, const detail::job_cause &cause)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/jobs/include/atlas/jobs/job_graph.hpp#L83)

Translate a terminal cause for an exception-based coordinator.

<a name="classatlas_1_1jobs_1_1graph__error_1ada01d81998f0804c2313f464c2e98672"></a>

### `failure`

```cpp
const job_failure & atlas::jobs::graph_error::failure() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/jobs/include/atlas/jobs/job_graph.hpp#L86)

The original typed failure, including its scheduler-assigned identity.

<a name="classatlas_1_1jobs_1_1graph__error_1af7bb15461b2b906208d593947430a1c1"></a>

### `job_name`

```cpp
const std::string & atlas::jobs::graph_error::job_name() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/jobs/include/atlas/jobs/job_graph.hpp#L92)

Return the stable job name associated with this failure wrapper.

<a name="classatlas_1_1jobs_1_1graph__error_1ab8fa6bda4cb2ede672908a111e132138"></a>

### `cause`

```cpp
std::exception_ptr atlas::jobs::graph_error::cause() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/jobs/include/atlas/jobs/job_graph.hpp#L94)

Return the original exception retained by the named failure wrapper.

