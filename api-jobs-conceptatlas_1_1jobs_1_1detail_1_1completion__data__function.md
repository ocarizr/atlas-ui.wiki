# atlas::jobs::detail::completion_data_function

[Library index](library-jobs)

```cpp
template<typename Function, typename Data>
concept atlas::jobs::detail::completion_data_function = 
    empty_callable<Function> && job_invocable<Function, job_context&, const task_handle&, Data&>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/jobs/include/atlas/jobs/completion_callbacks.hpp#L79)

Capture-free notification additionally receiving its explicit retained input.

