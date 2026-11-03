# atlas::jobs::job_sanitizer_options

[Library index](library-jobs)

[Source](https://github.com/ocarizr/atlas-ui/blob/1f8d38323eb599afb237f18e69b43eceb04e14d6/libs/jobs/include/atlas/jobs/job_sanitizer.hpp#L99)

Explicit cache-line heuristic and bounded report capacity for declared-access checks.

## Public Attrib

<a name="structatlas_1_1jobs_1_1job__sanitizer__options_1a845260dddc43dc543a03ff48051259c9"></a>

### `cache_line_size`

```cpp
std::size_t atlas::jobs::job_sanitizer_options::cache_line_size {64}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/1f8d38323eb599afb237f18e69b43eceb04e14d6/libs/jobs/include/atlas/jobs/job_sanitizer.hpp#L102)

Configured power-of-two cache-line heuristic; this is not hardware discovery.

<a name="structatlas_1_1jobs_1_1job__sanitizer__options_1a038913aac93c888139f52a7bb1168eb5"></a>

### `diagnostic_limit`

```cpp
std::size_t atlas::jobs::job_sanitizer_options::diagnostic_limit {128}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/1f8d38323eb599afb237f18e69b43eceb04e14d6/libs/jobs/include/atlas/jobs/job_sanitizer.hpp#L104)

Maximum retained access findings; excess observations increment dropped counts.

Configurable heuristic, not hardware discovery.

