# atlas::scripting::domain_message

[Library index](library-scripting)

[Source](https://github.com/ocarizr/atlas-ui/blob/a7b8de968bb41a6f931b30175a4ff14df8d65c91/libs/scripting/include/atlas/scripting/domain.hpp#L44)

Coordinator-to-domain ingress; no Lua object crosses an interpreter boundary.

## Public Attrib

<a name="structatlas_1_1scripting_1_1domain__message_1ada59084cac2f9515b3cfbb25a7861105"></a>

### `destination`

```cpp
instance_handle atlas::scripting::domain_message::destination
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a7b8de968bb41a6f931b30175a4ff14df8d65c91/libs/scripting/include/atlas/scripting/domain.hpp#L46)

Exact domain, instance and generation.

<a name="structatlas_1_1scripting_1_1domain__message_1a5e43e4a5945898b8ac0f911c8e8f7b90"></a>

### `sequence`

```cpp
std::uint64_t atlas::scripting::domain_message::sequence = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a7b8de968bb41a6f931b30175a4ff14df8d65c91/libs/scripting/include/atlas/scripting/domain.hpp#L47)

Strictly increasing ingress sequence.

<a name="structatlas_1_1scripting_1_1domain__message_1a158852b14bb499196e09d65d10fcf6e0"></a>

### `frame`

```cpp
std::uint64_t atlas::scripting::domain_message::frame = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a7b8de968bb41a6f931b30175a4ff14df8d65c91/libs/scripting/include/atlas/scripting/domain.hpp#L48)

Exact admitted logical frame.

<a name="structatlas_1_1scripting_1_1domain__message_1a4c4ac61bcd3578e5833e466690648ad5"></a>

### `handler`

```cpp
std::string atlas::scripting::domain_message::handler
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a7b8de968bb41a6f931b30175a4ff14df8d65c91/libs/scripting/include/atlas/scripting/domain.hpp#L49)

Receiver event vocabulary.

<a name="structatlas_1_1scripting_1_1domain__message_1ae834a6e90771a5343ba2698e9dfdb750"></a>

### `arguments`

```cpp
std::vector<mvvm::value> atlas::scripting::domain_message::arguments
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a7b8de968bb41a6f931b30175a4ff14df8d65c91/libs/scripting/include/atlas/scripting/domain.hpp#L50)

Owned typed scalars/snapshots.

