# atlas::memory::memory_resource

[Library index](library-memory)

[Source](https://github.com/ocarizr/atlas-ui/blob/dece52cc12db18a52dfd6487d45204c45d55d855/libs/memory/include/atlas/memory/memory_resource.hpp#L40)

Thread-safe adapter over the configured allocator, without global allocation replacement.

Resource owners must outlive every borrowing PMR container and job scratch scope. Shared consumers such as the streamer can retain ownership beyond application service teardown. Allocations may be released by another thread, with their original size/alignment.

## Public Func

<a name="classatlas_1_1memory_1_1memory__resource_1a53f2e9e8e2b9be159e4710f9dd217edc"></a>

### `memory_resource`

```cpp
atlas::memory::memory_resource::memory_resource(resource_options options={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/dece52cc12db18a52dfd6487d45204c45d55d855/libs/memory/include/atlas/memory/memory_resource.hpp#L44)

Select observation policy; backend selection belongs to the build/composition policy.

<a name="classatlas_1_1memory_1_1memory__resource_1a0c1bb4e81918ad353cabc135e2bca757"></a>

### `backend_name`

```cpp
std::string_view atlas::memory::memory_resource::backend_name() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/dece52cc12db18a52dfd6487d45204c45d55d855/libs/memory/include/atlas/memory/memory_resource.hpp#L46)

Identify the actual backend selected for this build, including the ASan fallback.

<a name="classatlas_1_1memory_1_1memory__resource_1a103f95e9bc8fc215a337d4eb7955972c"></a>

### `statistics`

```cpp
allocation_statistics atlas::memory::memory_resource::statistics() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/dece52cc12db18a52dfd6487d45204c45d55d855/libs/memory/include/atlas/memory/memory_resource.hpp#L48)

Snapshot optional counters; all fields stay zero when collection is disabled.

