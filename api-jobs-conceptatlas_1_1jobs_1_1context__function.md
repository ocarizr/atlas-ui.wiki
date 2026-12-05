# atlas::jobs::context_function

[Library index](library-jobs)

```cpp
template<typename Function>
concept atlas::jobs::context_function = 
    (std::is_empty_v<Function> ||
     (std::is_pointer_v<Function> && std::is_function_v<std::remove_pointer_t<Function>>)) &&
    std::invocable<Function&, job_context&> &&
    std::same_as<std::invoke_result_t<Function&, job_context&>, void>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2a63e3965b84dbcd2c850a4f90120e6f6d9abbb3/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L47)

Capture-free void callback receiving only the executor-created context.

