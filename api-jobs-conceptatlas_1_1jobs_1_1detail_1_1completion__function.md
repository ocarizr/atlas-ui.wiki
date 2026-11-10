# atlas::jobs::detail::completion_function

[Library index](library-jobs)

```cpp
template<typename Function>
concept atlas::jobs::detail::completion_function = 
    empty_callable<Function> && std::invocable<Function&, job_context&, const task_handle&> &&
    std::same_as<std::invoke_result_t<Function&, job_context&, const task_handle&>, void>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e8aeac22e22124d808ff9cfc1e166896bb43f507/libs/jobs/include/atlas/jobs/completion_callbacks.hpp#L74)

Capture-free notification accepting its context and immutable completed source handle.

