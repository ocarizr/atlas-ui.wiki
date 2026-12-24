# atlas::jobs::job_id

[Library index](library-jobs)

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/jobs/include/atlas/jobs/job_graph.hpp#L30)

Graph-builder-local identity; default and foreign IDs cannot name accepted nodes.

## Public Func

<a name="classatlas_1_1jobs_1_1job__id_1aaac8a6e01faa0804543e254d04a8250c"></a>

### `job_id`

```cpp
atlas::jobs::job_id::job_id()=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/jobs/include/atlas/jobs/job_graph.hpp#L35)

Create an empty builder-local node ID; graph operations reject it until assigned by add.

<a name="classatlas_1_1jobs_1_1job__id_1aece32b6643e47b0c8a2d22e657464798"></a>

### `id`

```cpp
std::uint64_t atlas::jobs::job_id::id() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/jobs/include/atlas/jobs/job_graph.hpp#L38)

One-based identity within the graph builder, or zero for an empty ID.

