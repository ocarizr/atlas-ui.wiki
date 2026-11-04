# atlas::jobs::detail::empty_callable

[Library index](library-jobs)

```cpp
template<typename Function>
concept atlas::jobs::detail::empty_callable = 
    std::is_empty_v<Function> ||
    (std::is_pointer_v<Function> && std::is_function_v<std::remove_pointer_t<Function>>)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/dece52cc12db18a52dfd6487d45204c45d55d855/libs/jobs/include/atlas/jobs/completion_callbacks.hpp#L68)

Stateless callable object or pointer to a free function; closures carrying state are rejected.

