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

[Source](https://github.com/ocarizr/atlas-ui/blob/e9e0b061dfc7f6aeaa5fd657c567db3bd9eeafe9/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L47)

Capture-free void callback receiving only the executor-created context.

