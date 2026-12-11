# atlas::input::event_batch

[Library index](library-input)

[Source](https://github.com/ocarizr/atlas-ui/blob/2b8d64a6da7d863a20ef8eee8a1926e50bae4d2d/libs/input/include/atlas/input/events.hpp#L68)

No subscription or SDK lifetime crosses this value boundary.

## Public Attrib

<a name="structatlas_1_1input_1_1event__batch_1a4546ffae275268dbfdb5933d03abb257"></a>

### `events`

```cpp
std::array<event, 256> atlas::input::event_batch::events {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2b8d64a6da7d863a20ef8eee8a1926e50bae4d2d/libs/input/include/atlas/input/events.hpp#L70)

Bounded transport with no event allocation.

<a name="structatlas_1_1input_1_1event__batch_1a574880f76e64142a356c25b070a3e844"></a>

### `count`

```cpp
std::size_t atlas::input::event_batch::count = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2b8d64a6da7d863a20ef8eee8a1926e50bae4d2d/libs/input/include/atlas/input/events.hpp#L71)

Initialized entries in FIFO order.

<a name="structatlas_1_1input_1_1event__batch_1aca5f71baef783286b6d439811cd40832"></a>

### `overflow`

```cpp
bool atlas::input::event_batch::overflow = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2b8d64a6da7d863a20ef8eee8a1926e50bae4d2d/libs/input/include/atlas/input/events.hpp#L72)

Batch replaced with one source reset on overflow.

## Public Func

<a name="structatlas_1_1input_1_1event__batch_1aada5a06c5fe8992029004ea95c252039"></a>

### `values`

```cpp
std::span< const event > atlas::input::event_batch::values() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2b8d64a6da7d863a20ef8eee8a1926e50bae4d2d/libs/input/include/atlas/input/events.hpp#L75)

Borrow only while this fixed transport remains alive.

Borrow while the batch remains alive and unchanged.

