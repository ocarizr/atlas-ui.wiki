# atlas::jobs::detail::completion_data_function

[Library index](library-jobs)

```cpp
template<typename Function, typename Data>
concept atlas::jobs::detail::completion_data_function = 
    empty_callable<Function> && job_invocable<Function, job_context&, const task_handle&, Data&>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/jobs/include/atlas/jobs/completion_callbacks.hpp#L79)

Capture-free notification additionally receiving its explicit retained input.

