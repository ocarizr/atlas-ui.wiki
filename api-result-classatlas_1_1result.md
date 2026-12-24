# atlas::result

[Library index](library-result)

```cpp
template <class T, result_payload E>
class atlas::result
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/result/include/atlas/result/result.hpp#L20)

Move construction preserves the source branch. Assignment cannot replace a live branch.

## Public Func

<a name="classatlas_1_1result_1a8e3615dc61a2fc8a731f05a2647c6c50"></a>

### `result`

```cpp
atlas::result< T, E >::result(const result &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/result/include/atlas/result/result.hpp#L35)

Keep ownership explicit even for copyable payloads.

<a name="classatlas_1_1result_1a5f81ada06157e8a3e494b818b26717e9"></a>

### `operator=`

```cpp
result & atlas::result< T, E >::operator=(const result &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/result/include/atlas/result/result.hpp#L37)

Forbid replacement by copy.

<a name="classatlas_1_1result_1ae0cb590a32a13da2bd02f15898355a41"></a>

### `result`

```cpp
atlas::result< T, E >::result(result &&) noexcept=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/result/include/atlas/result/result.hpp#L39)

Transfer the active payload without changing either discriminator.

<a name="classatlas_1_1result_1a82c50cf5f3a48b15a167ff0a3f7640d5"></a>

### `operator=`

```cpp
result & atlas::result< T, E >::operator=(result &&)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/result/include/atlas/result/result.hpp#L41)

Forbid replacement by move.

<a name="classatlas_1_1result_1a170b54e96f5319705a4219a5083f437c"></a>

### `~result`

```cpp
atlas::result< T, E >::~result()=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/result/include/atlas/result/result.hpp#L43)

Destroy just the active alternative.

<a name="classatlas_1_1result_1a7b28b0df6e9e4cb86fbea9397f0bea5f"></a>

### `has_value`

```cpp
bool atlas::result< T, E >::has_value() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/result/include/atlas/result/result.hpp#L63)

True for success, including void completion.

<a name="classatlas_1_1result_1a65b0680b0ce23a3ed7273f0e187b7dd4"></a>

### `value_if`

```cpp
T * atlas::result< T, E >::value_if() &noexcept
requires (!std::is_void_v<T>)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/result/include/atlas/result/result.hpp#L69)

Borrow the value while this result lives, or return null on failure.

<a name="classatlas_1_1result_1a6e213d9f35a2e5bb049d9f1f65e9d945"></a>

### `value_if`

```cpp
const T * atlas::result< T, E >::value_if() const &noexcept
requires (!std::is_void_v<T>)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/result/include/atlas/result/result.hpp#L76)

Read the stored value on success.

<a name="classatlas_1_1result_1ae3531b806d2f28fd79a2737567f1f9f2"></a>

### `error_if`

```cpp
E * atlas::result< T, E >::error_if() &noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/result/include/atlas/result/result.hpp#L83)

Borrow the error while this result lives, or return null on success.

<a name="classatlas_1_1result_1a76c62fa516e523ec04d73ebbe247ccf1"></a>

### `error_if`

```cpp
const E * atlas::result< T, E >::error_if() const &noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/result/include/atlas/result/result.hpp#L89)

Read the stored error on failure.

<a name="classatlas_1_1result_1a09233edddaa339b9967a529f1fe78e9c"></a>

### `value_if`

```cpp
const T * atlas::result< T, E >::value_if() const &&=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/result/include/atlas/result/result.hpp#L95)

Never borrow a value from a temporary.

<a name="classatlas_1_1result_1a656afc0122ec67ff6a84f91d62cce92f"></a>

### `error_if`

```cpp
const E * atlas::result< T, E >::error_if() const &&=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/result/include/atlas/result/result.hpp#L97)

Never borrow an error from a temporary.

## Public Static Func

<a name="classatlas_1_1result_1ad89830ff8d061c0810c9b02a07769d9b"></a>

### `success`

```cpp
template <class... Args>
static constexpr result atlas::result< T, E >::success(Args &&... args) noexcept
requires (std::is_void_v<T> ? sizeof...(Args) == 0 : std::is_nothrow_constructible_v<T, Args...>)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/result/include/atlas/result/result.hpp#L49)

Construct the value in place, or complete without a value for void.

<a name="classatlas_1_1result_1a48b2fba57f6ca5121be35642b6cbff1a"></a>

### `failure`

```cpp
template <class... Args>
static constexpr result atlas::result< T, E >::failure(Args &&... args) noexcept
requires std::is_nothrow_constructible_v<E, Args...>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/result/include/atlas/result/result.hpp#L57)

Construct a domain error in place.

