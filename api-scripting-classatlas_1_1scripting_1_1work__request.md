# atlas::scripting::work_request

[Library index](library-scripting)

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/scripting/include/atlas/scripting/session.hpp#L60)

Bounded native work description; workers only see owned values and cancellation.

## Public Attrib

<a name="classatlas_1_1scripting_1_1work__request_1a1d556814efe3e6ce87571b7902ab008e"></a>

### `id`

```cpp
std::uint64_t atlas::scripting::work_request::id = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/scripting/include/atlas/scripting/session.hpp#L63)

Session generation-local identity, never a Lua reference.

<a name="classatlas_1_1scripting_1_1work__request_1af4a1b06ea1d777e6aed7275d00c7270c"></a>

### `name`

```cpp
std::string atlas::scripting::work_request::name
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/scripting/include/atlas/scripting/session.hpp#L64)

Host-registered operation vocabulary.

<a name="classatlas_1_1scripting_1_1work__request_1a1e83f5a5c334824d91485b6a4e59f741"></a>

### `arguments`

```cpp
std::vector<mvvm::value> atlas::scripting::work_request::arguments
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/scripting/include/atlas/scripting/session.hpp#L65)

Owned immutable-by-convention job inputs.

<a name="classatlas_1_1scripting_1_1work__request_1ad0c5650378d1bddfc0d8b06298961e38"></a>

### `cancellation`

```cpp
std::stop_token atlas::scripting::work_request::cancellation
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/scripting/include/atlas/scripting/session.hpp#L66)

Requested on reload, failure or shutdown.

## Public Func

<a name="classatlas_1_1scripting_1_1work__request_1a829195c149063100af03e28d68707bbb"></a>

### `complete`

```cpp
bool atlas::scripting::work_request::complete(std::span< const mvvm::value > values={}, bool success=true) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/scripting/include/atlas/scripting/session.hpp#L68)

Submit exactly one bounded result without touching the interpreter.

Thread-safe single acceptance; false after duplicate, cancellation or stale generation.

