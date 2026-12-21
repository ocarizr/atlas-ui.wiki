# atlas::jobs::scratch_options

[Library index](library-jobs)

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/jobs/include/atlas/jobs/job_memory.hpp#L14)

Per-task monotonic block/budget policy with a caller-owned concurrent upstream allocator.

## Public Attrib

<a name="structatlas_1_1jobs_1_1scratch__options_1a096981716af5222a04398781d21d8396"></a>

### `block_size`

```cpp
std::size_t atlas::jobs::scratch_options::block_size {4096}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/jobs/include/atlas/jobs/job_memory.hpp#L17)

Preferred scratch block size in bytes.

<a name="structatlas_1_1jobs_1_1scratch__options_1a0830b5654613790739f0f0298d07c0c4"></a>

### `max_reserved_bytes`

```cpp
std::size_t atlas::jobs::scratch_options::max_reserved_bytes {std::size_t{4} * 1024 * 1024}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/jobs/include/atlas/jobs/job_memory.hpp#L19)

Maximum reserved scratch storage per used task, excluding allocator metadata.

<a name="structatlas_1_1jobs_1_1scratch__options_1afa7e8912c156b0c9c1a430631410f7df"></a>

### `upstream`

```cpp
std::pmr::memory_resource* atlas::jobs::scratch_options::upstream {std::pmr::new_delete_resource()}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/jobs/include/atlas/jobs/job_memory.hpp#L22)

Borrowed upstream allocator; it must outlive allocations and support concurrent scopes.

