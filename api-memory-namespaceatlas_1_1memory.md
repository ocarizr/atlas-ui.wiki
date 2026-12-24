# atlas::memory

[Library index](library-memory)

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/memory/include/atlas/memory/memory_resource.hpp#L15)



- [atlas::memory::allocation](api-memory-classatlas_1_1memory_1_1allocation)

- [atlas::memory::allocation_statistics](api-memory-structatlas_1_1memory_1_1allocation__statistics)

- [atlas::memory::memory_resource](api-memory-classatlas_1_1memory_1_1memory__resource)

- [atlas::memory::reservation](api-memory-classatlas_1_1memory_1_1reservation)

- [atlas::memory::reservation_buffer](api-memory-classatlas_1_1memory_1_1reservation__buffer)

- [atlas::memory::reservation_error](api-memory-structatlas_1_1memory_1_1reservation__error)

- [atlas::memory::resource_options](api-memory-structatlas_1_1memory_1_1resource__options)

## Enum

<a name="memory__resource_8hpp_1a8052f60b03f520e6a630714097f4854f"></a>

### `allocation_errc`

```cpp
allocation_errc
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/memory/include/atlas/memory/memory_resource.hpp#L21)

Distinguish malformed requests from a backend that cannot supply storage.

<a name="memory__resource_8hpp_1a8052f60b03f520e6a630714097f4854fa0181b84c792eb178181854d09c8fe7b9"></a>

#### `invalid_size`

Size exceeds the largest representable pointer difference.

<a name="memory__resource_8hpp_1a8052f60b03f520e6a630714097f4854fa832636db3533916a74c962eb246d5b08"></a>

#### `invalid_alignment`

Alignment must be a representable power of two.

<a name="memory__resource_8hpp_1a8052f60b03f520e6a630714097f4854fae349d735a5fa5b10d9770031e669c477"></a>

#### `exhausted`

The configured allocator declined the request.

<a name="reservation_8hpp_1a3c992e10c886ac9d56829857c5b60f84"></a>

### `reservation_errc`

```cpp
reservation_errc
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/memory/include/atlas/memory/reservation.hpp#L19)

Distinguish malformed requests, insufficient capacity and temporary contention.

<a name="reservation_8hpp_1a3c992e10c886ac9d56829857c5b60f84a0181b84c792eb178181854d09c8fe7b9"></a>

#### `invalid_size`

Requests must fit a positive pointer difference.

<a name="reservation_8hpp_1a3c992e10c886ac9d56829857c5b60f84a832636db3533916a74c962eb246d5b08"></a>

#### `invalid_alignment`

Alignment must be a representable power of two.

<a name="reservation_8hpp_1a3c992e10c886ac9d56829857c5b60f84ae349d735a5fa5b10d9770031e669c477"></a>

#### `exhausted`

Payload and alignment padding cannot fit.

<a name="reservation_8hpp_1a3c992e10c886ac9d56829857c5b60f84a8bc1b2f84252c3df4edd53e4aad097a7"></a>

#### `busy`

Another reservation still owns this buffer.

## Func

<a name="memory__resource_8hpp_1a2203078dacb9a3b14c74358997c9bdd4"></a>

### `make_resource`

```cpp
std::shared_ptr< memory_resource > atlas::memory::make_resource(resource_options options={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/memory/include/atlas/memory/memory_resource.hpp#L116)

Create a shared allocator owner usable by any PMR-aware subsystem.

