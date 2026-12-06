# atlas::jobs_diagnostics

[Library index](library-jobs_diagnostics)

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/jobs_diagnostics/include/atlas/jobs_diagnostics/causal_trace.hpp#L10)



- [atlas::jobs_diagnostics::causal_capture](api-jobs_diagnostics-structatlas_1_1jobs__diagnostics_1_1causal__capture)

## Func

<a name="causal__trace_8hpp_1a5793119afd5b0b9493e8587d18a4e200"></a>

### `write_causal_trace`

```cpp
void atlas::jobs_diagnostics::write_causal_trace(std::ostream &output, std::span< const causal_capture > captures, std::uint32_t process_id=1)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/jobs_diagnostics/include/atlas/jobs_diagnostics/causal_trace.hpp#L28)

Export body/queue/join intervals, dependencies, spawn and joins on a common timeline.

Runtime IDs distinguish task namespaces within one process. Each runtime may appear once; snapshots from different processes need separate process IDs/documents. Pending/dropped counts and missing endpoints remain explicit. Terminal snapshots do not show live callbacks, infer hidden dependencies or reconstruct an exact critical path. No storage is opened by this adapter. - **output**: Caller-owned stream, written after validation/serialization succeeds.

- **captures**: Bounded native snapshots, taken after idle for complete terminal graphs.

- **process_id**: Positive caller-assigned Chrome process identity.

<a name="observer_8hpp_1a1e58c777b00f96bec87d7e50f1c65ab0"></a>

### `make_observer`

```cpp
std::shared_ptr< jobs::job_observer > atlas::jobs_diagnostics::make_observer(std::shared_ptr< diagnostics::logger > log, std::shared_ptr< diagnostics::profiler > profile)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/jobs_diagnostics/include/atlas/jobs_diagnostics/observer.hpp#L15)

At least one destination is required. Destinations outlive all accepted observations. Returns null when immutable capture/logging policy makes all terminal delivery unnecessary.

