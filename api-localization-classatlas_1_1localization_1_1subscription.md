# atlas::localization::subscription

[Library index](library-localization)

[Source](https://github.com/ocarizr/atlas-ui/blob/c61f8e273a56b230da25ed691ba9447efa1357a2/libs/localization/include/atlas/localization/context.hpp#L34)

Move-only cancellation token; destruction never invokes user code.

## Public Func

<a name="classatlas_1_1localization_1_1subscription_1a5b95b104a75bf0dc71f795be760cb195"></a>

### `subscription`

```cpp
atlas::localization::subscription::subscription()=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c61f8e273a56b230da25ed691ba9447efa1357a2/libs/localization/include/atlas/localization/context.hpp#L37)

An empty token owns no registration.

<a name="classatlas_1_1localization_1_1subscription_1a33f3d1ee7192e5594ad48e93d2587df0"></a>

### `~subscription`

```cpp
atlas::localization::subscription::~subscription()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c61f8e273a56b230da25ed691ba9447efa1357a2/libs/localization/include/atlas/localization/context.hpp#L38)

Disable delivery even if a notification batch is already captured.

<a name="classatlas_1_1localization_1_1subscription_1ab49fe6622eabf4f7a4684c06a0ebf4f2"></a>

### `subscription`

```cpp
atlas::localization::subscription::subscription(subscription &&) noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c61f8e273a56b230da25ed691ba9447efa1357a2/libs/localization/include/atlas/localization/context.hpp#L39)

Transfer cancellation ownership.

<a name="classatlas_1_1localization_1_1subscription_1aae7313be60ba77d2c82608eedf68ce5e"></a>

### `operator=`

```cpp
subscription & atlas::localization::subscription::operator=(subscription &&) noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c61f8e273a56b230da25ed691ba9447efa1357a2/libs/localization/include/atlas/localization/context.hpp#L40)

Cancel the previous registration.

<a name="classatlas_1_1localization_1_1subscription_1a3985d393c2214ff606949996abae8b7d"></a>

### `subscription`

```cpp
atlas::localization::subscription::subscription(const subscription &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c61f8e273a56b230da25ed691ba9447efa1357a2/libs/localization/include/atlas/localization/context.hpp#L41)

Registrations have one owner.

<a name="classatlas_1_1localization_1_1subscription_1a544149be233d6cc3765f64b8b0c276b1"></a>

### `operator=`

```cpp
subscription & atlas::localization::subscription::operator=(const subscription &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c61f8e273a56b230da25ed691ba9447efa1357a2/libs/localization/include/atlas/localization/context.hpp#L42)

No aliasing cancellation tokens.

<a name="classatlas_1_1localization_1_1subscription_1a303941865b90d52e5cb7f479c71804a0"></a>

### `reset`

```cpp
void atlas::localization::subscription::reset() noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c61f8e273a56b230da25ed691ba9447efa1357a2/libs/localization/include/atlas/localization/context.hpp#L43)

Safe after the context has been destroyed.

