# atlas::jobs::graph_handle

[Library index](library-jobs)

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/jobs/include/atlas/jobs/job_graph.hpp#L87)

Retained sealed-graph execution state for per-node status and original failures. Copies share the entire snapshot reservation. Waiting does not return capacity while handles or running/retiring graph entries still own the snapshot, including an empty graph result.

## Public Func

<a name="classatlas_1_1jobs_1_1graph__handle_1a50970dddf90974f1d0e71343828cdd66"></a>

### `graph_handle`

```cpp
atlas::jobs::graph_handle::graph_handle()=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/jobs/include/atlas/jobs/job_graph.hpp#L91)

Create an empty handle or retain one accepted sealed-graph execution.

<a name="classatlas_1_1jobs_1_1graph__handle_1a554129754168746f2214e7570d3cbe59"></a>

### `status`

```cpp
job_status atlas::jobs::graph_handle::status(const job_id &job) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/jobs/include/atlas/jobs/job_graph.hpp#L95)

Read the current execution status; terminal status publishes immutable results.

- **job**: Handle/ID belonging to this runtime or graph builder.

<a name="classatlas_1_1jobs_1_1graph__handle_1a3c0a2be9b06bfc5409cedb1895a6b277"></a>

### `exception`

```cpp
std::exception_ptr atlas::jobs::graph_handle::exception(const job_id &job) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/jobs/include/atlas/jobs/job_graph.hpp#L97)

Only directly failed callbacks have an exception; skipped jobs have none.

