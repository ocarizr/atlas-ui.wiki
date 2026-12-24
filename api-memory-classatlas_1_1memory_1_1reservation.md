# atlas::memory::reservation

[Library index](library-memory)

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/memory/include/atlas/memory/reservation.hpp#L36)

Exclusive access to raw bytes until destruction, transferable across threads.

## Public Func

<a name="classatlas_1_1memory_1_1reservation_1aa1ff718c58038100a76593fa50509300"></a>

### `reservation`

```cpp
atlas::memory::reservation::reservation(reservation &&other) noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/memory/include/atlas/memory/reservation.hpp#L50)

Leave the source empty and unable to release a subsequent admission.

<a name="classatlas_1_1memory_1_1reservation_1a49dc927d693514df61469c4e8a01aea9"></a>

### `~reservation`

```cpp
atlas::memory::reservation::~reservation()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/memory/include/atlas/memory/reservation.hpp#L56)

Return the entire buffer after its last use.

<a name="classatlas_1_1memory_1_1reservation_1afd52c71a1098ea473284c1fc07e0db41"></a>

### `bytes`

```cpp
std::span< std::byte > atlas::memory::reservation::bytes() &noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/memory/include/atlas/memory/reservation.hpp#L65)

Borrow bytes only while the owning reservation is alive.

