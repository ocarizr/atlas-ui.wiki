# atlas::scripting::debug_message

[Library index](library-scripting)

[Source](https://github.com/ocarizr/atlas-ui/blob/b3418d1606cc0e6f01b64ba2b0794787d298d748/libs/scripting/include/atlas/scripting/debugger.hpp#L14)

One bounded line receive without interpreting debugger messages in a worker.

## Public Type

<a name="structatlas_1_1scripting_1_1debug__message_1af4ffc72917f7e6e6ac319ea768825217"></a>

### `status`

```cpp
status
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3418d1606cc0e6f01b64ba2b0794787d298d748/libs/scripting/include/atlas/scripting/debugger.hpp#L17)

Distinguish complete data, a bounded poll and a disconnected peer.

<a name="structatlas_1_1scripting_1_1debug__message_1af4ffc72917f7e6e6ac319ea768825217ab2fdab230a2c39f3595a947861863cb7"></a>

#### `ready`

A complete protocol line is available.

<a name="structatlas_1_1scripting_1_1debug__message_1af4ffc72917f7e6e6ac319ea768825217a90272dda245ae1fb3cf197e91a8689dc"></a>

#### `timeout`

No complete line arrived within the selected wait.

<a name="structatlas_1_1scripting_1_1debug__message_1af4ffc72917f7e6e6ac319ea768825217a349e686330723975502e9ef4f939a5ac"></a>

#### `closed`

The peer disconnected or the adapter was closed.

## Public Attrib

<a name="structatlas_1_1scripting_1_1debug__message_1af95a50451f52e13b96343ad7c3526abc"></a>

### `state`

```cpp
status atlas::scripting::debug_message::state = status::timeout
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3418d1606cc0e6f01b64ba2b0794787d298d748/libs/scripting/include/atlas/scripting/debugger.hpp#L23)

No message by default.

<a name="structatlas_1_1scripting_1_1debug__message_1a972cb99b083506376c698237acd2cd1f"></a>

### `line`

```cpp
std::string atlas::scripting::debug_message::line
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3418d1606cc0e6f01b64ba2b0794787d298d748/libs/scripting/include/atlas/scripting/debugger.hpp#L24)

Complete line excluding its terminator; transport caps retained bytes.

