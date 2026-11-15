# atlas::memory::resource_options

[Library index](library-memory)

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/memory/include/atlas/memory/memory_resource.hpp#L16)

Optional observation policy; disabled counters avoid shared atomic updates per allocation.

## Public Attrib

<a name="structatlas_1_1memory_1_1resource__options_1ac8d81467ce471a1cfcd7e0b70fe751d4"></a>

### `collect_statistics`

```cpp
bool atlas::memory::resource_options::collect_statistics {false}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/memory/include/atlas/memory/memory_resource.hpp#L19)

Record requested-byte ownership, not allocator caches or process working set.

