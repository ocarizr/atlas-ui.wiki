# atlas::jobs::job_function

[Library index](library-jobs)

```cpp
template<typename Function, typename Data>
concept atlas::jobs::job_function = 
    detail::empty_callable<Function> && detail::job_invocable<Function, job_context&, Data&>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L40)

Stateless job receiving its context and an explicit mutable payload.

