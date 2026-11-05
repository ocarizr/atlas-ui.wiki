# atlas::jobs::detail::empty_callable

[Library index](library-jobs)

```cpp
template<typename Function>
concept atlas::jobs::detail::empty_callable = 
    std::is_empty_v<Function> ||
    (std::is_pointer_v<Function> && std::is_function_v<std::remove_pointer_t<Function>>)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/d9f5876abfd632cefede1b05eaeefa169258383e/libs/jobs/include/atlas/jobs/completion_callbacks.hpp#L68)

Stateless callable object or pointer to a free function; closures carrying state are rejected.

