# atlas::renderer::resource_statistics

[Library index](library-renderer)

[Source](https://github.com/ocarizr/atlas-ui/blob/7482338358c1a44755efa4cb7a22127859a8d744/libs/renderer/include/atlas/renderer/resources.hpp#L104)

Snapshot separates logical payload, charged allocation ranges and allocator-reserved heaps.

## Public Attrib

<a name="structatlas_1_1renderer_1_1resource__statistics_1a2ba78e2ae54cc91dc987b19a374d1be1"></a>

### `live_resources`

```cpp
std::size_t atlas::renderer::resource_statistics::live_resources = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/7482338358c1a44755efa4cb7a22127859a8d744/libs/renderer/include/atlas/renderer/resources.hpp#L106)

Live buffer/texture handles.

<a name="structatlas_1_1renderer_1_1resource__statistics_1aab16a894f777aa36aad9b3ce39f33617"></a>

### `retired_resources`

```cpp
std::size_t atlas::renderer::resource_statistics::retired_resources = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/7482338358c1a44755efa4cb7a22127859a8d744/libs/renderer/include/atlas/renderer/resources.hpp#L107)

Invalidated handles still retaining allocations.

<a name="structatlas_1_1renderer_1_1resource__statistics_1aa249a331cfe577cd04145f1523de8285"></a>

### `live_descriptors`

```cpp
std::size_t atlas::renderer::resource_statistics::live_descriptors = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/7482338358c1a44755efa4cb7a22127859a8d744/libs/renderer/include/atlas/renderer/resources.hpp#L108)

Live SRV handles.

<a name="structatlas_1_1renderer_1_1resource__statistics_1a11a0db43fdc88e8d3c4909bef02e7783"></a>

### `retired_descriptors`

```cpp
std::size_t atlas::renderer::resource_statistics::retired_descriptors = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/7482338358c1a44755efa4cb7a22127859a8d744/libs/renderer/include/atlas/renderer/resources.hpp#L109)

SRV slots waiting for GPU completion.

<a name="structatlas_1_1renderer_1_1resource__statistics_1a8062afeb73d1350e63c8ab9fe5a70d3e"></a>

### `allocation_bytes`

```cpp
std::uint64_t atlas::renderer::resource_statistics::allocation_bytes =
0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/7482338358c1a44755efa4cb7a22127859a8d744/libs/renderer/include/atlas/renderer/resources.hpp#L110)

Charged aligned allocation ranges, including retired resources.

<a name="structatlas_1_1renderer_1_1resource__statistics_1a867e24ff6df755059a2584e04e89f802"></a>

### `staging_bytes`

```cpp
std::uint64_t atlas::renderer::resource_statistics::staging_bytes = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/7482338358c1a44755efa4cb7a22127859a8d744/libs/renderer/include/atlas/renderer/resources.hpp#L112)

Pending upload footprints.

<a name="structatlas_1_1renderer_1_1resource__statistics_1ab615b7900719209895d83575cc9e4086"></a>

### `pending_transfers`

```cpp
std::size_t atlas::renderer::resource_statistics::pending_transfers = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/7482338358c1a44755efa4cb7a22127859a8d744/libs/renderer/include/atlas/renderer/resources.hpp#L113)

Retained command allocators/lists and optional staging.

<a name="structatlas_1_1renderer_1_1resource__statistics_1a879c66d7e134d09d8bc0e66607a96e4d"></a>

### `reserved_heap_bytes`

```cpp
std::uint64_t atlas::renderer::resource_statistics::reserved_heap_bytes =
0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/7482338358c1a44755efa4cb7a22127859a8d744/libs/renderer/include/atlas/renderer/resources.hpp#L114)

Device-wide D3D12MA heap reservation; not the admission quota.

