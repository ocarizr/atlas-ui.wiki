# atlas::jobs::detail::completion_function

[Library index](library-jobs)

```cpp
template<typename Function>
concept atlas::jobs::detail::completion_function = 
    empty_callable<Function> && job_invocable<Function, job_context&, const task_handle&>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/jobs/include/atlas/jobs/completion_callbacks.hpp#L74)

Capture-free notification accepting its context and immutable completed source handle.

