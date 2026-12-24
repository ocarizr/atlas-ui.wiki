# atlas::memory::memory_resource

[Library index](library-memory)

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/memory/include/atlas/memory/memory_resource.hpp#L78)

Thread-safe adapter over the configured allocator, without global allocation replacement.

Resource owners must outlive every borrowing PMR container and job scratch scope. Shared consumers such as the streamer can retain ownership beyond application service teardown. Allocations may be released by another thread, with their original size/alignment.

## Public Func

<a name="classatlas_1_1memory_1_1memory__resource_1a1bcfb5f59d3b563a7c641a52a07e99c4"></a>

### `memory_resource`

```cpp
atlas::memory::memory_resource::memory_resource(resource_options options={}) noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/memory/include/atlas/memory/memory_resource.hpp#L82)

Select observation policy; backend selection belongs to the build/composition policy.

<a name="classatlas_1_1memory_1_1memory__resource_1ad2216560cdd6ce3a31b22d2d5d92a34d"></a>

### `try_allocate`

```cpp
result< allocation, allocation_errc > atlas::memory::memory_resource::try_allocate(std::size_t bytes, std::size_t alignment=alignof(std::max_align_t)) noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/memory/include/atlas/memory/memory_resource.hpp#L85)

Request owned, aligned bytes without unwinding or changing the standard PMR API.

<a name="classatlas_1_1memory_1_1memory__resource_1a0c1bb4e81918ad353cabc135e2bca757"></a>

### `backend_name`

```cpp
std::string_view atlas::memory::memory_resource::backend_name() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/memory/include/atlas/memory/memory_resource.hpp#L87)

Identify the actual backend selected for this build, including the ASan fallback.

<a name="classatlas_1_1memory_1_1memory__resource_1a103f95e9bc8fc215a337d4eb7955972c"></a>

### `statistics`

```cpp
allocation_statistics atlas::memory::memory_resource::statistics() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/memory/include/atlas/memory/memory_resource.hpp#L89)

Snapshot optional counters; all fields stay zero when collection is disabled.

