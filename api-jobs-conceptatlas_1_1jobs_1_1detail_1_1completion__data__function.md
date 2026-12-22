# atlas::jobs::detail::completion_data_function

[Library index](library-jobs)

```cpp
template<typename Function, typename Data>
concept atlas::jobs::detail::completion_data_function = 
    empty_callable<Function> && job_invocable<Function, job_context&, const task_handle&, Data&>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e645b366565e5da2d874fe644269752527de69f0/libs/jobs/include/atlas/jobs/completion_callbacks.hpp#L79)

Capture-free notification additionally receiving its explicit retained input.

