# atlas::jobs::detail::job_invocable

[Library index](library-jobs)

```cpp
template<class Function, class... Args>
concept atlas::jobs::detail::job_invocable =  std::invocable<Function&, Args...> &&
                        (std::same_as<std::invoke_result_t<Function&, Args...>, void> ||
                         (std::same_as<std::invoke_result_t<Function&, Args...>, job_result> &&
                          std::is_nothrow_invocable_v<Function&, Args...>))
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/jobs/include/atlas/jobs/job_result.hpp#L43)

Legacy callbacks return exactly void. Explicit callbacks cannot unwind.

