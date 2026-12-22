# atlas::jobs::graph_handle

[Library index](library-jobs)

[Source](https://github.com/ocarizr/atlas-ui/blob/e645b366565e5da2d874fe644269752527de69f0/libs/jobs/include/atlas/jobs/job_graph.hpp#L107)

Retained sealed-graph execution state for per-node status and original failures. Copies share the entire snapshot reservation. Waiting does not return capacity while handles or running/retiring graph entries still own the snapshot, including an empty graph result.

## Public Func

<a name="classatlas_1_1jobs_1_1graph__handle_1a50970dddf90974f1d0e71343828cdd66"></a>

### `graph_handle`

```cpp
atlas::jobs::graph_handle::graph_handle()=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e645b366565e5da2d874fe644269752527de69f0/libs/jobs/include/atlas/jobs/job_graph.hpp#L111)

Create an empty handle or retain one accepted sealed-graph execution.

<a name="classatlas_1_1jobs_1_1graph__handle_1a554129754168746f2214e7570d3cbe59"></a>

### `status`

```cpp
job_status atlas::jobs::graph_handle::status(const job_id &job) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e645b366565e5da2d874fe644269752527de69f0/libs/jobs/include/atlas/jobs/job_graph.hpp#L115)

Read the current execution status; terminal status publishes immutable results.

- **job**: Handle/ID belonging to this runtime or graph builder.

<a name="classatlas_1_1jobs_1_1graph__handle_1a1e2be3ddfbeed5f5f62d97c7b425273e"></a>

### `outcome`

```cpp
job_result atlas::jobs::graph_handle::outcome(const job_id &job) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e645b366565e5da2d874fe644269752527de69f0/libs/jobs/include/atlas/jobs/job_graph.hpp#L117)

Read a terminal result or report an invalid or unfinished node without waiting.

<a name="classatlas_1_1jobs_1_1graph__handle_1a3c0a2be9b06bfc5409cedb1895a6b277"></a>

### `exception`

```cpp
std::exception_ptr atlas::jobs::graph_handle::exception(const job_id &job) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e645b366565e5da2d874fe644269752527de69f0/libs/jobs/include/atlas/jobs/job_graph.hpp#L119)

Only directly failed callbacks have an exception; skipped jobs have none.

