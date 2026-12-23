# atlas::jobs::context_function

[Library index](library-jobs)

```cpp
template<typename Function>
concept atlas::jobs::context_function = 
    detail::empty_callable<Function> && detail::job_invocable<Function, job_context&>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L45)

Stateless job receiving only the executor-created context.

