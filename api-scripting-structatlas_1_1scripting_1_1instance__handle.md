# atlas::scripting::instance_handle

[Library index](library-scripting)

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/scripting/include/atlas/scripting/domain.hpp#L38)

Nonreused domain/registration identity and generation checked before Lua access.

## Public Attrib

<a name="structatlas_1_1scripting_1_1instance__handle_1a3d7e9f2319207ff250506a46ba8c1191"></a>

### `domain`

```cpp
std::uint64_t atlas::scripting::instance_handle::domain = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/scripting/include/atlas/scripting/domain.hpp#L40)

Nonzero domain lifetime identity.

<a name="structatlas_1_1scripting_1_1instance__handle_1acca84e5c9d304c68241adb1333bee1c6"></a>

### `sequence`

```cpp
std::uint64_t atlas::scripting::instance_handle::sequence = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/scripting/include/atlas/scripting/domain.hpp#L41)

Nonreused registration identity.

<a name="structatlas_1_1scripting_1_1instance__handle_1a1318bd1ffdc270eb4d5fcdcee0aabad1"></a>

### `generation`

```cpp
std::uint64_t atlas::scripting::instance_handle::generation = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/scripting/include/atlas/scripting/domain.hpp#L42)

Reload generation; zero is never live.

## Public Func

<a name="structatlas_1_1scripting_1_1instance__handle_1a88843cd55a5d987e978cf5d7da665b69"></a>

### `operator==`

```cpp
bool atlas::scripting::instance_handle::operator==(const instance_handle &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/scripting/include/atlas/scripting/domain.hpp#L43)

All identity components matter.

