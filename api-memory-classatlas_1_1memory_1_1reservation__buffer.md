# atlas::memory::reservation_buffer

[Library index](library-memory)

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/memory/include/atlas/memory/reservation.hpp#L73)

One outstanding reservation per buffer. Both this object and its exclusively borrowed storage must outlive all reservations and calls.

## Public Func

<a name="classatlas_1_1memory_1_1reservation__buffer_1a375de0951f3e8ba5af652ac9908fcbda"></a>

### `reservation_buffer`

```cpp
atlas::memory::reservation_buffer::reservation_buffer(std::span< std::byte > storage) noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/memory/include/atlas/memory/reservation.hpp#L80)

Bind preallocated storage without accessing its contents.

<a name="classatlas_1_1memory_1_1reservation__buffer_1afc1c6b985ded8d93249154b585573769"></a>

### `reserved_bytes`

```cpp
std::size_t atlas::memory::reservation_buffer::reserved_bytes() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/memory/include/atlas/memory/reservation.hpp#L85)

Sample the current payload size, excluding alignment padding.

<a name="classatlas_1_1memory_1_1reservation__buffer_1ab5d22340d0bb02ec36fdc896e6137f80"></a>

### `try_reserve`

```cpp
result< reservation, reservation_error > atlas::memory::reservation_buffer::try_reserve(std::size_t bytes, std::size_t alignment=alignof(std::max_align_t)) noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/memory/include/atlas/memory/reservation.hpp#L92)

Validate size and fit before attempting exclusive admission, without heap fallback.

