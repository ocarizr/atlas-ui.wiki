# atlas::jobs::job_callback

[Library index](library-jobs)

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/jobs/include/atlas/jobs/job_result.hpp#L68)

Copyable context-free work for graph snapshots and independent submissions.

## Public Func

<a name="classatlas_1_1jobs_1_1job__callback_1a04c6e3bd0e8178e61142f714a4e90858"></a>

### `job_callback`

```cpp
atlas::jobs::job_callback::job_callback()=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/jobs/include/atlas/jobs/job_result.hpp#L74)

An empty callback is rejected before admission.

<a name="classatlas_1_1jobs_1_1job__callback_1a0abdfcc23f6c04f45441b857305dd876"></a>

### `job_callback`

```cpp
template <class Function>
atlas::jobs::job_callback::job_callback(Function &&function)
requires (!std::same_as<std::decay_t<Function>, job_callback> && detail::job_invocable<std::decay_t<Function>> && std::is_copy_constructible_v<std::decay_t<Function>>)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/jobs/include/atlas/jobs/job_result.hpp#L81)

Adapt legacy void or nonthrowing [job_result](api-jobs-namespaceatlas_1_1jobs#job__result_8hpp_1aaf5c268d045157a002db4cf884b7b550) callbacks before type erasure.

<a name="classatlas_1_1jobs_1_1job__callback_1a94c3ecf1ace10be6dadaf88bb7c33ddc"></a>

### `operator bool`

```cpp
atlas::jobs::job_callback::operator bool() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/jobs/include/atlas/jobs/job_result.hpp#L99)

Check for a callable before admitting it to the pool.

<a name="classatlas_1_1jobs_1_1job__callback_1a2cfcf729ae9af64d6842db5ede955a4d"></a>

### `operator()`

```cpp
job_result atlas::jobs::job_callback::operator()() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/jobs/include/atlas/jobs/job_result.hpp#L105)

Invoke the validated callback. Legacy invocations may unwind to the worker boundary.

