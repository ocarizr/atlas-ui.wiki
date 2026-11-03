# atlas::jobs::graph_error

[Library index](library-jobs)

[Source](https://github.com/ocarizr/atlas-ui/blob/c02a746d8a62c119bb4d1b93e04ccdc02cfdfd81/libs/jobs/include/atlas/jobs/job_graph.hpp#L64)

Named execution failure retaining the original exception as its cause.

## Public Func

<a name="classatlas_1_1jobs_1_1graph__error_1ae898d5a43141fefccfa1aea5fc1debc7"></a>

### `graph_error`

```cpp
atlas::jobs::graph_error::graph_error(std::string job_name, const std::exception_ptr &cause)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c02a746d8a62c119bb4d1b93e04ccdc02cfdfd81/libs/jobs/include/atlas/jobs/job_graph.hpp#L71)

Initialize named execution failure retaining the original exception as its cause.

- **job_name**: Diagnostic name associated with the stable failure cause.

- **cause**: Original failure retained without replacing its exception identity.

<a name="classatlas_1_1jobs_1_1graph__error_1af7bb15461b2b906208d593947430a1c1"></a>

### `job_name`

```cpp
const std::string & atlas::jobs::graph_error::job_name() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c02a746d8a62c119bb4d1b93e04ccdc02cfdfd81/libs/jobs/include/atlas/jobs/job_graph.hpp#L73)

Return the stable job name associated with this failure wrapper.

<a name="classatlas_1_1jobs_1_1graph__error_1ab8fa6bda4cb2ede672908a111e132138"></a>

### `cause`

```cpp
std::exception_ptr atlas::jobs::graph_error::cause() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c02a746d8a62c119bb4d1b93e04ccdc02cfdfd81/libs/jobs/include/atlas/jobs/job_graph.hpp#L75)

Return the original exception retained by the named failure wrapper.

