# atlas::jobs::detail::completion_function

[Library index](library-jobs)

```cpp
template<typename Function>
concept atlas::jobs::detail::completion_function = 
    empty_callable<Function> && job_invocable<Function, job_context&, const task_handle&>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/jobs/include/atlas/jobs/completion_callbacks.hpp#L74)

Capture-free notification accepting its context and immutable completed source handle.

