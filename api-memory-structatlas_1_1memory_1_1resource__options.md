# atlas::memory::resource_options

[Library index](library-memory)

[Source](https://github.com/ocarizr/atlas-ui/blob/33a2874c1aac573795139727063a7b3e19b54667/libs/memory/include/atlas/memory/memory_resource.hpp#L16)

Optional observation policy; disabled counters avoid shared atomic updates per allocation.

## Public Attrib

<a name="structatlas_1_1memory_1_1resource__options_1ac8d81467ce471a1cfcd7e0b70fe751d4"></a>

### `collect_statistics`

```cpp
bool atlas::memory::resource_options::collect_statistics {false}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/33a2874c1aac573795139727063a7b3e19b54667/libs/memory/include/atlas/memory/memory_resource.hpp#L19)

Record requested-byte ownership, not allocator caches or process working set.

