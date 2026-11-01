# atlas::jobs::detail::empty_callable

[Library index](library-jobs)

```cpp
template<typename Function>
concept atlas::jobs::detail::empty_callable = 
    std::is_empty_v<Function> ||
    (std::is_pointer_v<Function> && std::is_function_v<std::remove_pointer_t<Function>>)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b4789a7e91cc689ba5e599bb6c6618f99ff5bb9d/libs/jobs/include/atlas/jobs/completion_callbacks.hpp#L68)

Stateless callable object or pointer to a free function; closures carrying state are rejected.

