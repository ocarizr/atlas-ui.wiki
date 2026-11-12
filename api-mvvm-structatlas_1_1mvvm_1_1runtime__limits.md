# atlas::mvvm::runtime_limits

[Library index](library-mvvm)

[Source](https://github.com/ocarizr/atlas-ui/blob/122daf2893822ef647d503b7cd788f3e9399b112/libs/mvvm/include/atlas/mvvm/view_model.hpp#L61)

Frame-wide budgets include callback-produced and coalesced demands.

## Public Attrib

<a name="structatlas_1_1mvvm_1_1runtime__limits_1af6a36857d24ddb557474a1a3c1a52764"></a>

### `max_commands`

```cpp
std::size_t atlas::mvvm::runtime_limits::max_commands = 256
```

[Source](https://github.com/ocarizr/atlas-ui/blob/122daf2893822ef647d503b7cd788f3e9399b112/libs/mvvm/include/atlas/mvvm/view_model.hpp#L63)

Total admitted demands per frame, at most 65536.

<a name="structatlas_1_1mvvm_1_1runtime__limits_1a48e8d49e11e57175e5c74756cfa25939"></a>

### `max_arguments`

```cpp
std::size_t atlas::mvvm::runtime_limits::max_arguments = 1024
```

[Source](https://github.com/ocarizr/atlas-ui/blob/122daf2893822ef647d503b7cd788f3e9399b112/libs/mvvm/include/atlas/mvvm/view_model.hpp#L64)

Retained queue values, at most 1048576.

<a name="structatlas_1_1mvvm_1_1runtime__limits_1a7f50bd859ceeab04ee2ed2b49bea7696"></a>

### `max_payload_bytes`

```cpp
std::size_t atlas::mvvm::runtime_limits::max_payload_bytes = 262144
```

[Source](https://github.com/ocarizr/atlas-ui/blob/122daf2893822ef647d503b7cd788f3e9399b112/libs/mvvm/include/atlas/mvvm/view_model.hpp#L65)

Text bytes admitted per frame, at most 16777216.

<a name="structatlas_1_1mvvm_1_1runtime__limits_1a1a26b06da77a0f0f5805f8759c47adcb"></a>

### `max_subscriptions`

```cpp
std::size_t atlas::mvvm::runtime_limits::max_subscriptions = 256
```

[Source](https://github.com/ocarizr/atlas-ui/blob/122daf2893822ef647d503b7cd788f3e9399b112/libs/mvvm/include/atlas/mvvm/view_model.hpp#L66)

At most 65536 retained observers.

<a name="structatlas_1_1mvvm_1_1runtime__limits_1a841e572d7054ecdfce7088f7f0b711ff"></a>

### `max_callbacks`

```cpp
std::size_t atlas::mvvm::runtime_limits::max_callbacks = 4096
```

[Source](https://github.com/ocarizr/atlas-ui/blob/122daf2893822ef647d503b7cd788f3e9399b112/libs/mvvm/include/atlas/mvvm/view_model.hpp#L67)

At most 1048576 attempts; bounds feedback cycles.

<a name="structatlas_1_1mvvm_1_1runtime__limits_1a971f42a9060efe1fff398a2a323f1205"></a>

### `max_warning_details`

```cpp
std::size_t atlas::mvvm::runtime_limits::max_warning_details = 4
```

[Source](https://github.com/ocarizr/atlas-ui/blob/122daf2893822ef647d503b7cd788f3e9399b112/libs/mvvm/include/atlas/mvvm/view_model.hpp#L68)

Coalescing conflict diagnostics per frame.

