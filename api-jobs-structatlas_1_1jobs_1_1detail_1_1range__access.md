# atlas::jobs::detail::range_access

[Library index](library-jobs)

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L69)

Internal range adapter borrows scope labels and stages ready children in bounded groups.

## Public Static Func

<a name="structatlas_1_1jobs_1_1detail_1_1range__access_1a52fe544980784d343aa4f1b4faf1eada"></a>

### `label`

```cpp
static std::pair< std::string_view, std::string_view > atlas::jobs::detail::range_access::label(const job_context &context)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L72)

Borrow immutable labels while the active callback and its descendants live.

<a name="structatlas_1_1jobs_1_1detail_1_1range__access_1a7df91add95fdce19824c0bf7878b471d"></a>

### `submit`

```cpp
static void atlas::jobs::detail::range_access::submit(const job_context &context, std::span< ready_task > requests)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/jobs/include/atlas/jobs/job_dispatcher.hpp#L74)

Prepare/publish at most eight ready children, joining every admitted prefix.

