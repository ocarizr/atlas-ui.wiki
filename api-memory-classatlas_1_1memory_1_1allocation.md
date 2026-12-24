# atlas::memory::allocation

[Library index](library-memory)

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/memory/include/atlas/memory/memory_resource.hpp#L29)

Unique owner of checked storage. The supplying resource must outlive this owner.

## Public Func

<a name="classatlas_1_1memory_1_1allocation_1a03754c30695b91d014bb631d5c60dd41"></a>

### `allocation`

```cpp
atlas::memory::allocation::allocation(allocation &&other) noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/memory/include/atlas/memory/memory_resource.hpp#L41)

Transfer responsibility for release, including zero-byte allocations.

<a name="classatlas_1_1memory_1_1allocation_1a66a5418622cdcc247f62f24277744bf9"></a>

### `~allocation`

```cpp
atlas::memory::allocation::~allocation()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/memory/include/atlas/memory/memory_resource.hpp#L43)

Return the bytes to the original allocator exactly once.

<a name="classatlas_1_1memory_1_1allocation_1a0e3868f650798cd765ab10cf0b5d38e9"></a>

### `bytes`

```cpp
std::span< std::byte > atlas::memory::allocation::bytes() &noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/memory/include/atlas/memory/memory_resource.hpp#L46)

Borrow the payload while this owner lives.

