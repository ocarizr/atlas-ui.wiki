# atlas::scripting::debug_transport

[Library index](library-scripting)

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/scripting/include/atlas/scripting/debugger.hpp#L28)

Development-only connection to a local debugger; methods run on the VM owner.

## Public Func

<a name="classatlas_1_1scripting_1_1debug__transport_1a629637158ea98d57cf324be32850c3a3"></a>

### `~debug_transport`

```cpp
virtual atlas::scripting::debug_transport::~debug_transport()=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/scripting/include/atlas/scripting/debugger.hpp#L31)

Release native resources outside VM callbacks.

<a name="classatlas_1_1scripting_1_1debug__transport_1aca1db5ec5b3fc374d63f3e7c625885e8"></a>

### `connect`

```cpp
virtual bool atlas::scripting::debug_transport::connect(std::uint16_t port)=0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/scripting/include/atlas/scripting/debugger.hpp#L32)

Connect only to loopback.

<a name="classatlas_1_1scripting_1_1debug__transport_1a247f2f01644bdc140f37a3168610b5a1"></a>

### `send`

```cpp
virtual void atlas::scripting::debug_transport::send(std::string_view bytes)=0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/scripting/include/atlas/scripting/debugger.hpp#L33)

Send bounded debugger protocol bytes.

<a name="classatlas_1_1scripting_1_1debug__transport_1a3cec57bc50c798382992ffda66b34f9a"></a>

### `receive`

```cpp
virtual debug_message atlas::scripting::debug_transport::receive(double timeout_seconds)=0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/scripting/include/atlas/scripting/debugger.hpp#L34)

Bounded wait, including pauses.

<a name="classatlas_1_1scripting_1_1debug__transport_1a08cd34c264d6b8835e36ec66fa9cca06"></a>

### `close`

```cpp
virtual void atlas::scripting::debug_transport::close() noexcept=0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/scripting/include/atlas/scripting/debugger.hpp#L35)

Idempotent disconnect; never call Lua.

