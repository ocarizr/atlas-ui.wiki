# atlas::jobs::job_graph

[Library index](library-jobs)

[Source](https://github.com/ocarizr/atlas-ui/blob/9bc7d4b120a2473cf908a4eab90f7fbf7b2b0c38/libs/jobs/include/atlas/jobs/job_graph.hpp#L113)

Build on one coordinator. submit_graph(graph) validates and snapshots the graph; later edits or destruction of this builder do not change accepted executions.

## Public Func

<a name="classatlas_1_1jobs_1_1job__graph_1a5691c27b76a7702838d959f7558a85ce"></a>

### `job_graph`

```cpp
atlas::jobs::job_graph::job_graph()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9bc7d4b120a2473cf908a4eab90f7fbf7b2b0c38/libs/jobs/include/atlas/jobs/job_graph.hpp#L117)

Create an empty coordinator-owned graph builder or move an existing builder.

<a name="classatlas_1_1jobs_1_1job__graph_1a48ff51f679585a46837bbb8eb8ec348b"></a>

### `~job_graph`

```cpp
atlas::jobs::job_graph::~job_graph()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9bc7d4b120a2473cf908a4eab90f7fbf7b2b0c38/libs/jobs/include/atlas/jobs/job_graph.hpp#L119)

Release job graph resources and complete its scoped cleanup.

<a name="classatlas_1_1jobs_1_1job__graph_1ab665b5aa23dbcb5f71a8fdf81be84bd5"></a>

### `job_graph`

```cpp
atlas::jobs::job_graph::job_graph(job_graph &&) noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9bc7d4b120a2473cf908a4eab90f7fbf7b2b0c38/libs/jobs/include/atlas/jobs/job_graph.hpp#L121)

Create an empty coordinator-owned graph builder or move an existing builder.

<a name="classatlas_1_1jobs_1_1job__graph_1a1b5980ca99590611e26b1d7145f9a00e"></a>

### `operator=`

```cpp
job_graph & atlas::jobs::job_graph::operator=(job_graph &&) noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9bc7d4b120a2473cf908a4eab90f7fbf7b2b0c38/libs/jobs/include/atlas/jobs/job_graph.hpp#L123)

Transfer the owned state and leave the moved-from object safely destructible.

<a name="classatlas_1_1jobs_1_1job__graph_1aefaf59d31628e4bdd162faaa93591716"></a>

### `job_graph`

```cpp
atlas::jobs::job_graph::job_graph(const job_graph &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9bc7d4b120a2473cf908a4eab90f7fbf7b2b0c38/libs/jobs/include/atlas/jobs/job_graph.hpp#L125)

Create an empty coordinator-owned graph builder or move an existing builder.

<a name="classatlas_1_1jobs_1_1job__graph_1a17ecb7864f46fc9d3f64ed43fe217ae2"></a>

### `operator=`

```cpp
job_graph & atlas::jobs::job_graph::operator=(const job_graph &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9bc7d4b120a2473cf908a4eab90f7fbf7b2b0c38/libs/jobs/include/atlas/jobs/job_graph.hpp#L127)

Disable copy construction/assignment to preserve unique lifecycle ownership.

<a name="classatlas_1_1jobs_1_1job__graph_1aaa0969844502638c80dea558e974d4b5"></a>

### `add`

```cpp
job_id atlas::jobs::job_graph::add(std::string name, std::function< void()> callback)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9bc7d4b120a2473cf908a4eab90f7fbf7b2b0c38/libs/jobs/include/atlas/jobs/job_graph.hpp#L136)

Add a named callback to the coordinator-owned graph builder and return its builder-local identity.

- **name**: Case-sensitive diagnostic or metric name; metric names must be nonempty bounded UTF-8.

- **callback**: User work retained by the graph/legacy submission; it must terminate without worker-side waits.

<a name="classatlas_1_1jobs_1_1job__graph_1a7bb5cd47cf320c0e55f4d5f31e695e65"></a>

### `precedes`

```cpp
void atlas::jobs::job_graph::precedes(const job_id &prerequisite, const job_id &dependent)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9bc7d4b120a2473cf908a4eab90f7fbf7b2b0c38/libs/jobs/include/atlas/jobs/job_graph.hpp#L138)

Repeated edges are harmless. Foreign/default IDs are rejected immediately.

