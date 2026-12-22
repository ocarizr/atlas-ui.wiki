# atlas::jobs::context_function

[Library index](library-jobs)

```cpp
template<typename Function>
concept atlas::jobs::context_function = 
    detail::empty_callable<Function> && detail::job_invocable<Function, job_context&>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L45)

Stateless job receiving only the executor-created context.

