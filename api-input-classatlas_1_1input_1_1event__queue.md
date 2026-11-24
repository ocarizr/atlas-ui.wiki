# atlas::input::event_queue

[Library index](library-input)

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/input/include/atlas/input/events.hpp#L82)

SDK callbacks on other threads require their own bounded ingress adapter.

## Public Func

<a name="classatlas_1_1input_1_1event__queue_1a26d6f101f324d75e2b6ea2fcd3f50587"></a>

### `event_queue`

```cpp
atlas::input::event_queue::event_queue()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/input/include/atlas/input/events.hpp#L85)

Create a unique source on its collecting owner.

<a name="classatlas_1_1input_1_1event__queue_1a4a3298c05a927b52a20e69cc3f1e25d7"></a>

### `event_queue`

```cpp
atlas::input::event_queue::event_queue(const event_queue &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/input/include/atlas/input/events.hpp#L86)

One producer/drainer owner, not an MPSC queue.

<a name="classatlas_1_1input_1_1event__queue_1ae74e0ffd40ae4fdc1d6e34a9f4382be2"></a>

### `operator=`

```cpp
event_queue & atlas::input::event_queue::operator=(const event_queue &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/input/include/atlas/input/events.hpp#L87)

Preserve source identity.

<a name="classatlas_1_1input_1_1event__queue_1ad6c4d303abfc99936fed304a1be772f4"></a>

### `try_push`

```cpp
bool atlas::input::event_queue::try_push(event value) noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/input/include/atlas/input/events.hpp#L89)

Nonwaiting owner publication; false on wrong thread/full.

<a name="classatlas_1_1input_1_1event__queue_1a07911f6093528d0269936a75c27fa23b"></a>

### `drain`

```cpp
event_batch atlas::input::event_queue::drain()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/input/include/atlas/input/events.hpp#L90)

Owner drain without waiting for input or allocating event storage.

<a name="classatlas_1_1input_1_1event__queue_1af34594992afe8138fd56908774d5d4c0"></a>

### `source`

```cpp
std::uint64_t atlas::input::event_queue::source() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/input/include/atlas/input/events.hpp#L92)

Immutable source identity.

