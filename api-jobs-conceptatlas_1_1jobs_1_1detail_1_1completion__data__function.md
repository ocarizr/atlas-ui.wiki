# atlas::jobs::detail::completion_data_function

[Library index](library-jobs)

```cpp
template<typename Function, typename Data>
concept atlas::jobs::detail::completion_data_function = 
    empty_callable<Function> && job_invocable<Function, job_context&, const task_handle&, Data&>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/jobs/include/atlas/jobs/completion_callbacks.hpp#L79)

Capture-free notification additionally receiving its explicit retained input.

