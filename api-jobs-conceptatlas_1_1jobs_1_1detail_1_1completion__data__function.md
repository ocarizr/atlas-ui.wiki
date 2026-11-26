# atlas::jobs::detail::completion_data_function

[Library index](library-jobs)

```cpp
template<typename Function, typename Data>
concept atlas::jobs::detail::completion_data_function = 
    empty_callable<Function> &&
    std::invocable<Function&, job_context&, const task_handle&, Data&> &&
    std::same_as<std::invoke_result_t<Function&, job_context&, const task_handle&, Data&>, void>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5c07384a6b7cfe6d12b67ce0882121deaa98009b/libs/jobs/include/atlas/jobs/completion_callbacks.hpp#L80)

Capture-free notification additionally receiving its explicit retained input.

