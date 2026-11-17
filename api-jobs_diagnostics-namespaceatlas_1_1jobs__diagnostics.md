# atlas::jobs_diagnostics

[Library index](library-jobs_diagnostics)

[Source](https://github.com/ocarizr/atlas-ui/blob/98bb2841e4f7696a323287ebc03eb541bed7dfc0/libs/jobs_diagnostics/include/atlas/jobs_diagnostics/observer.hpp#L11)



## Func

<a name="observer_8hpp_1a1e58c777b00f96bec87d7e50f1c65ab0"></a>

### `make_observer`

```cpp
std::shared_ptr< jobs::job_observer > atlas::jobs_diagnostics::make_observer(std::shared_ptr< diagnostics::logger > log, std::shared_ptr< diagnostics::profiler > profile)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/98bb2841e4f7696a323287ebc03eb541bed7dfc0/libs/jobs_diagnostics/include/atlas/jobs_diagnostics/observer.hpp#L15)

At least one destination is required. Destinations outlive all accepted observations. A profile-only request returns null when library profiling probes are compiled out.

