# atlas::memory::allocation_statistics

[Library index](library-memory)

[Source](https://github.com/ocarizr/atlas-ui/blob/705d0ff18f8ed5ff99fb770d507510fe9c8ee683/libs/memory/include/atlas/memory/memory_resource.hpp#L23)

Independently sampled counters for allocations routed through this resource only.

## Public Attrib

<a name="structatlas_1_1memory_1_1allocation__statistics_1af21adada66dddf7a0f3c9a92efb0ae19"></a>

### `allocation_calls`

```cpp
std::size_t atlas::memory::allocation_statistics::allocation_calls {0}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/705d0ff18f8ed5ff99fb770d507510fe9c8ee683/libs/memory/include/atlas/memory/memory_resource.hpp#L26)

Successful allocation calls, including zero-byte requests.

<a name="structatlas_1_1memory_1_1allocation__statistics_1a2f2b7b68559a9586b967c7ad10069aeb"></a>

### `deallocation_calls`

```cpp
std::size_t atlas::memory::allocation_statistics::deallocation_calls {0}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/705d0ff18f8ed5ff99fb770d507510fe9c8ee683/libs/memory/include/atlas/memory/memory_resource.hpp#L28)

Matching deallocations performed through this resource.

<a name="structatlas_1_1memory_1_1allocation__statistics_1a3f5a7db3e805174261c64b9841ff960a"></a>

### `live_requested_bytes`

```cpp
std::size_t atlas::memory::allocation_statistics::live_requested_bytes {0}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/705d0ff18f8ed5ff99fb770d507510fe9c8ee683/libs/memory/include/atlas/memory/memory_resource.hpp#L30)

Requested bytes still owned by callers.

<a name="structatlas_1_1memory_1_1allocation__statistics_1ae75696c98c6bfb4d0260947e9c1544f7"></a>

### `peak_requested_bytes`

```cpp
std::size_t atlas::memory::allocation_statistics::peak_requested_bytes {0}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/705d0ff18f8ed5ff99fb770d507510fe9c8ee683/libs/memory/include/atlas/memory/memory_resource.hpp#L32)

Maximum observed sum of requested live bytes.

