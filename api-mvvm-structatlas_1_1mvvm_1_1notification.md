# atlas::mvvm::notification

[Library index](library-mvvm)

[Source](https://github.com/ocarizr/atlas-ui/blob/1b7011df0ad2ff137ef1b194b4108bcd2998ec91/libs/mvvm/include/atlas/mvvm/view_model.hpp#L18)

Borrowed only during one synchronous owner callback.

## Public Attrib

<a name="structatlas_1_1mvvm_1_1notification_1a06d9735a57b4d8153c09b551f248e108"></a>

### `kind`

```cpp
notification_kind atlas::mvvm::notification::kind
```

[Source](https://github.com/ocarizr/atlas-ui/blob/1b7011df0ad2ff137ef1b194b4108bcd2998ec91/libs/mvvm/include/atlas/mvvm/view_model.hpp#L20)

Address namespace.

<a name="structatlas_1_1mvvm_1_1notification_1a8f30291b2ade33343b120c27eac49153"></a>

### `index`

```cpp
std::uint32_t atlas::mvvm::notification::index
```

[Source](https://github.com/ocarizr/atlas-ui/blob/1b7011df0ad2ff137ef1b194b4108bcd2998ec91/libs/mvvm/include/atlas/mvvm/view_model.hpp#L21)

Definition-order slot in that namespace.

<a name="structatlas_1_1mvvm_1_1notification_1ac9216ea59da0215f466f9e8ad992f74b"></a>

### `arguments`

```cpp
std::span<const value> atlas::mvvm::notification::arguments
```

[Source](https://github.com/ocarizr/atlas-ui/blob/1b7011df0ad2ff137ef1b194b4108bcd2998ec91/libs/mvvm/include/atlas/mvvm/view_model.hpp#L22)

One committed new value for a field, ordered signal args.

<a name="structatlas_1_1mvvm_1_1notification_1a7763955084d6c00c4fa98afbcfaa9415"></a>

### `frame`

```cpp
std::uint64_t atlas::mvvm::notification::frame
```

[Source](https://github.com/ocarizr/atlas-ui/blob/1b7011df0ad2ff137ef1b194b4108bcd2998ec91/libs/mvvm/include/atlas/mvvm/view_model.hpp#L23)

Current increasing frame/transaction identity.

