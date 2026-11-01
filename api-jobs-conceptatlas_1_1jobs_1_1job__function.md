# atlas::jobs::job_function

[Library index](library-jobs)

```cpp
template<typename Function, typename Data>
concept atlas::jobs::job_function = 
    (std::is_empty_v<Function> ||
     (std::is_pointer_v<Function> && std::is_function_v<std::remove_pointer_t<Function>>)) &&
    std::invocable<Function&, job_context&, Data&> &&
    std::same_as<std::invoke_result_t<Function&, job_context&, Data&>, void>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/51002a056fc9b033f74846f2ef6fd1f8a37b5caf/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L39)

Capture-free void callback receiving the injected context and explicit mutable payload.

