# atlas::mvvm::notification

[Library index](library-mvvm)

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/mvvm/include/atlas/mvvm/view_model.hpp#L19)

Borrowed only during one synchronous owner callback.

## Public Attrib

<a name="structatlas_1_1mvvm_1_1notification_1a06d9735a57b4d8153c09b551f248e108"></a>

### `kind`

```cpp
notification_kind atlas::mvvm::notification::kind
```

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/mvvm/include/atlas/mvvm/view_model.hpp#L21)

Address namespace.

<a name="structatlas_1_1mvvm_1_1notification_1a8f30291b2ade33343b120c27eac49153"></a>

### `index`

```cpp
std::uint32_t atlas::mvvm::notification::index
```

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/mvvm/include/atlas/mvvm/view_model.hpp#L22)

Definition-order slot in that namespace.

<a name="structatlas_1_1mvvm_1_1notification_1ac9216ea59da0215f466f9e8ad992f74b"></a>

### `arguments`

```cpp
std::span<const value> atlas::mvvm::notification::arguments
```

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/mvvm/include/atlas/mvvm/view_model.hpp#L23)

One committed new value for a field, ordered signal args.

<a name="structatlas_1_1mvvm_1_1notification_1a7763955084d6c00c4fa98afbcfaa9415"></a>

### `frame`

```cpp
std::uint64_t atlas::mvvm::notification::frame
```

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/mvvm/include/atlas/mvvm/view_model.hpp#L24)

Current increasing frame/transaction identity.

<a name="structatlas_1_1mvvm_1_1notification_1afc02edf1bf33064a5d744c13abdc5d68"></a>

### `collection`

```cpp
const collection_notification* atlas::mvvm::notification::collection = nullptr
```

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/mvvm/include/atlas/mvvm/view_model.hpp#L25)

Borrowed collection transaction.

