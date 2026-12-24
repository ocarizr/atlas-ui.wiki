# atlas::memory::resource_options

[Library index](library-memory)

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/memory/include/atlas/memory/memory_resource.hpp#L54)

Optional observation policy; disabled counters avoid shared atomic updates per allocation.

## Public Attrib

<a name="structatlas_1_1memory_1_1resource__options_1ac8d81467ce471a1cfcd7e0b70fe751d4"></a>

### `collect_statistics`

```cpp
bool atlas::memory::resource_options::collect_statistics {false}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/memory/include/atlas/memory/memory_resource.hpp#L57)

Record requested-byte ownership, not allocator caches or process working set.

