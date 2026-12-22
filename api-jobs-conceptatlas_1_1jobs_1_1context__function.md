# atlas::jobs::context_function

[Library index](library-jobs)

```cpp
template<typename Function>
concept atlas::jobs::context_function = 
    detail::empty_callable<Function> && detail::job_invocable<Function, job_context&>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e645b366565e5da2d874fe644269752527de69f0/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L45)

Stateless job receiving only the executor-created context.

