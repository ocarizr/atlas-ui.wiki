# atlas::streaming::read_ticket

[Library index](library-streaming)

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/streaming/include/atlas/streaming/read_ticket.hpp#L58)

Movable observation of one accepted read. Destruction neither cancels nor waits.

## Friend

<a name="classatlas_1_1streaming_1_1read__ticket_1ab568b2150cae37d62dd34a116c5901f3"></a>

### `detail::read_operation`

```cpp
friend struct detail::read_operation
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/streaming/include/atlas/streaming/read_ticket.hpp#L95)



## Public Func

<a name="classatlas_1_1streaming_1_1read__ticket_1a7998888b19c27aa777e50823ee062b6c"></a>

### `read_ticket`

```cpp
atlas::streaming::read_ticket::read_ticket()=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/streaming/include/atlas/streaming/read_ticket.hpp#L61)

No associated read.

<a name="classatlas_1_1streaming_1_1read__ticket_1aefdd79aeda4838b3e6e26050b3fa7cc2"></a>

### `read_ticket`

```cpp
atlas::streaming::read_ticket::read_ticket(read_ticket &&) noexcept=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/streaming/include/atlas/streaming/read_ticket.hpp#L62)

Transfer observation.

<a name="classatlas_1_1streaming_1_1read__ticket_1a7a259299312b3675cae11d4c05ca70ca"></a>

### `operator=`

```cpp
read_ticket & atlas::streaming::read_ticket::operator=(read_ticket &&) noexcept=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/streaming/include/atlas/streaming/read_ticket.hpp#L63)

Replace observation.

<a name="classatlas_1_1streaming_1_1read__ticket_1a5705538b6f5910abcaca7cd8eac9073f"></a>

### `read_ticket`

```cpp
atlas::streaming::read_ticket::read_ticket(const read_ticket &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/streaming/include/atlas/streaming/read_ticket.hpp#L64)

Single consumer of legacy get.

<a name="classatlas_1_1streaming_1_1read__ticket_1afdf15b4ef86b5d4bd28a20471c1c98f6"></a>

### `operator=`

```cpp
read_ticket & atlas::streaming::read_ticket::operator=(const read_ticket &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/streaming/include/atlas/streaming/read_ticket.hpp#L65)

Transfer explicitly.

<a name="classatlas_1_1streaming_1_1read__ticket_1a380d9692958e9b4c8ca43451623fb8d8"></a>

### `valid`

```cpp
bool atlas::streaming::read_ticket::valid() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/streaming/include/atlas/streaming/read_ticket.hpp#L68)

Whether this ticket refers to an accepted read.

<a name="classatlas_1_1streaming_1_1read__ticket_1a9d75f74874c157df30418e5258be9b65"></a>

### `ready`

```cpp
bool atlas::streaming::read_ticket::ready() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/streaming/include/atlas/streaming/read_ticket.hpp#L74)

Observe completion without waiting, including from workers.

<a name="classatlas_1_1streaming_1_1read__ticket_1a767e2717ad7108f52f896a5c07dc6293"></a>

### `poll`

```cpp
std::optional< read_outcome > atlas::streaming::read_ticket::poll() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/streaming/include/atlas/streaming/read_ticket.hpp#L76)

Observe the published outcome without blocking. Empty while pending or invalid.

<a name="classatlas_1_1streaming_1_1read__ticket_1a174ba0e7696d48b0e23a883fffc9ef27"></a>

### `wait`

```cpp
read_outcome atlas::streaming::read_ticket::wait() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/streaming/include/atlas/streaming/read_ticket.hpp#L78)

Coordinator-only repeatable observation. Rejects job contexts even if ready.

<a name="classatlas_1_1streaming_1_1read__ticket_1a496a0d0225e8d88836cefb0c8b730b5b"></a>

### `wait_for`

```cpp
bool atlas::streaming::read_ticket::wait_for(std::chrono::milliseconds timeout) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/streaming/include/atlas/streaming/read_ticket.hpp#L80)

Coordinator-only bounded wait. False for timeout or an empty ticket.

<a name="classatlas_1_1streaming_1_1read__ticket_1a10c0f62fe8a348c024ba20ba92f11164"></a>

### `get`

```cpp
read_outcome atlas::streaming::read_ticket::get()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/streaming/include/atlas/streaming/read_ticket.hpp#L82)

Consume the ticket on a coordinator, propagating legacy delivery exceptions only.

<a name="classatlas_1_1streaming_1_1read__ticket_1a743fe336d1f1d37cee52bb79b207c43b"></a>

### `then`

```cpp
template <class Observer>
bool atlas::streaming::read_ticket::then(Observer observer) const
requires (std::is_nothrow_invocable_v<Observer&, read_outcome> && std::same_as<std::invoke_result_t<Observer&, read_outcome>, void>)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/streaming/include/atlas/streaming/read_ticket.hpp#L89)

Register one nonblocking notification, invoked inline if already retired.

**Return:** False for an invalid ticket, empty observer or duplicate registration.

