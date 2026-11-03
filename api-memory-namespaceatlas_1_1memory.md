# atlas::memory

[Library index](library-memory)

[Source](https://github.com/ocarizr/atlas-ui/blob/42b7b2d7eea63916b978b006cbf055db428381bf/libs/memory/include/atlas/memory/memory_resource.hpp#L12)



- [atlas::memory::resource_options](api-memory-structatlas_1_1memory_1_1resource__options)

- [atlas::memory::allocation_statistics](api-memory-structatlas_1_1memory_1_1allocation__statistics)

- [atlas::memory::memory_resource](api-memory-classatlas_1_1memory_1_1memory__resource)

## Func

<a name="memory__resource_8hpp_1a2203078dacb9a3b14c74358997c9bdd4"></a>

### `make_resource`

```cpp
std::shared_ptr< memory_resource > atlas::memory::make_resource(resource_options options={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/42b7b2d7eea63916b978b006cbf055db428381bf/libs/memory/include/atlas/memory/memory_resource.hpp#L70)

Create a shared allocator owner usable by any PMR-aware subsystem.

