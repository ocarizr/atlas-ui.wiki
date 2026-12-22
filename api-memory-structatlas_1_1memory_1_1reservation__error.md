# atlas::memory::reservation_error

[Library index](library-memory)

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/memory/include/atlas/memory/reservation.hpp#L28)

Preserve request details without retaining storage or formatting an error.

## Public Attrib

<a name="structatlas_1_1memory_1_1reservation__error_1a96af937375037b71809e6a446919e206"></a>

### `code`

```cpp
reservation_errc atlas::memory::reservation_error::code
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/memory/include/atlas/memory/reservation.hpp#L30)

Reason for refusal.

<a name="structatlas_1_1memory_1_1reservation__error_1aef355abd39a53c970348ad3d933c44cd"></a>

### `requested_bytes`

```cpp
std::size_t atlas::memory::reservation_error::requested_bytes
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/memory/include/atlas/memory/reservation.hpp#L31)

Unmodified request size.

<a name="structatlas_1_1memory_1_1reservation__error_1aa63493a566b5990e059e4c2261fb1677"></a>

### `alignment`

```cpp
std::size_t atlas::memory::reservation_error::alignment
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/memory/include/atlas/memory/reservation.hpp#L32)

Unmodified alignment.

