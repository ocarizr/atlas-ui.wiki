# atlas::jobs::context_function

[Library index](library-jobs)

```cpp
template<typename Function>
concept atlas::jobs::context_function = 
    detail::empty_callable<Function> && detail::job_invocable<Function, job_context&>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L45)

Stateless job receiving only the executor-created context.

