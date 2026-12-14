# atlas::jobs::detail::empty_callable

[Library index](library-jobs)

```cpp
template<typename Function>
concept atlas::jobs::detail::empty_callable = 
    std::is_empty_v<Function> ||
    (std::is_pointer_v<Function> && std::is_function_v<std::remove_pointer_t<Function>>)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/jobs/include/atlas/jobs/completion_callbacks.hpp#L68)

Stateless callable object or pointer to a free function; closures carrying state are rejected.

