# atlas::asset_crypto

[Library index](library-asset_crypto)

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/asset_crypto/include/atlas/asset_crypto/bundle_cipher.hpp#L15)



- [atlas::asset_crypto::secret](api-asset_crypto-structatlas_1_1asset__crypto_1_1secret)

- [atlas::asset_crypto::bundle_cipher](api-asset_crypto-classatlas_1_1asset__crypto_1_1bundle__cipher)

## Enum

<a name="bundle__cipher_8hpp_1a6a57c8df9399eeab9482d170a35b1bea"></a>

### `suite`

```cpp
suite
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/asset_crypto/include/atlas/asset_crypto/bundle_cipher.hpp#L19)

Stable version-one wire suite identifiers.

<a name="bundle__cipher_8hpp_1a6a57c8df9399eeab9482d170a35b1beaa334c4a4c42fdb79d7ebc3e73b517e6f8"></a>

#### `none`

Plaintext profile without a cipher.

<a name="bundle__cipher_8hpp_1a6a57c8df9399eeab9482d170a35b1beaa2216dca9a9855f9abda05c28312ed39a"></a>

#### `aes_256_gcm`

GCM with a 256-bit AES key.

<a name="bundle__cipher_8hpp_1a6a57c8df9399eeab9482d170a35b1beaa86879e54abb8e9cf5b84c67cf3978f99"></a>

#### `aes_128_gcm`

GCM with a 128-bit AES key.

<a name="bundle__cipher_8hpp_1a6a57c8df9399eeab9482d170a35b1beaaacc377c92072070f0039775a9f72ac4d"></a>

#### `chacha20_poly1305`

IETF ChaCha20 with Poly1305 authentication.

<a name="bundle__cipher_8hpp_1a9006485e7969067b2e78e07ca2d7a1c8"></a>

### `cipher_error`

```cpp
cipher_error
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/asset_crypto/include/atlas/asset_crypto/bundle_cipher.hpp#L60)

Recoverable adapter failures without provider internals or credential material.

<a name="bundle__cipher_8hpp_1a9006485e7969067b2e78e07ca2d7a1c8a73904d4cff5a9df27bc8f033ada24069"></a>

#### `unsupported_suite`

Unknown policy or a plaintext profile used for encryption.

<a name="bundle__cipher_8hpp_1a9006485e7969067b2e78e07ca2d7a1c8abf097699150841f5d41d0b354680410b"></a>

#### `invalid_key_id`

Credential version zero is reserved.

<a name="bundle__cipher_8hpp_1a9006485e7969067b2e78e07ca2d7a1c8ab4c08943c8c4b605e233af8e495d8b42"></a>

#### `allocation_failed`

Storage for the package-local cipher was unavailable.

<a name="bundle__cipher_8hpp_1a9006485e7969067b2e78e07ca2d7a1c8a0c095a0da3e709999be705e0df0d8829"></a>

#### `provider_failure`

A provider operation could not complete.

<a name="bundle__cipher_8hpp_1a9006485e7969067b2e78e07ca2d7a1c8a0181b84c792eb178181854d09c8fe7b9"></a>

#### `invalid_size`

An extent exceeds the provider's integer length limit.

<a name="bundle__cipher_8hpp_1a9006485e7969067b2e78e07ca2d7a1c8a047ef5b1ba6d5dcc4dbee37c075a2088"></a>

#### `authentication_failed`

The provider could not verify the supplied proof.

## Typedef

<a name="bundle__cipher_8hpp_1a9f7746ae87ac05529f7ddc3a6f425f36"></a>

### `key_id`

```cpp
using atlas::asset_crypto::key_id = std::uint32_t
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/asset_crypto/include/atlas/asset_crypto/bundle_cipher.hpp#L31)

Nonzero, immutable project credential version.

<a name="bundle__cipher_8hpp_1aa50b94ab87f1a14418a4b7696e8aa603"></a>

### `salt`

```cpp
using atlas::asset_crypto::salt = std::array<std::byte, 32>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/asset_crypto/include/atlas/asset_crypto/bundle_cipher.hpp#L32)

Fresh package derivation salt.

<a name="bundle__cipher_8hpp_1ac7c2fdb2ba113e13fc69100561543765"></a>

### `tag`

```cpp
using atlas::asset_crypto::tag = std::array<std::byte, 16>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/asset_crypto/include/atlas/asset_crypto/bundle_cipher.hpp#L33)

Complete AEAD authentication tag.

<a name="bundle__cipher_8hpp_1a584facb3eaee09394c924f34d13c19cc"></a>

### `key_provider`

```cpp
using atlas::asset_crypto::key_provider = std::function<std::shared_ptr<const secret>(key_id)>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/asset_crypto/include/atlas/asset_crypto/bundle_cipher.hpp#L57)

The caller supplies keys from outside the bundle and binds this callback to the project.

<a name="bundle__cipher_8hpp_1ab24194237f94f2d73a012618507cd592"></a>

### `cipher_result`

```cpp
template <class T>
using atlas::asset_crypto::cipher_result = atlas::result<T, cipher_error>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/asset_crypto/include/atlas/asset_crypto/bundle_cipher.hpp#L71)

Checked outcome of a bundle policy or authenticated extent operation.

## Var

<a name="bundle__cipher_8hpp_1a347d8a9331de3218c1df644287abd0db"></a>

### `tag_bytes`

```cpp
std::size_t atlas::asset_crypto::tag_bytes = std::tuple_size_v<tag>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/asset_crypto/include/atlas/asset_crypto/bundle_cipher.hpp#L35)

Full authentication tag length on wire.

<a name="bundle__cipher_8hpp_1a2e3820768c7b359b4b9d8709580de05b"></a>

### `trailer_bytes`

```cpp
std::size_t atlas::asset_crypto::trailer_bytes = 8 + std::tuple_size_v<salt> + tag_bytes
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/asset_crypto/include/atlas/asset_crypto/bundle_cipher.hpp#L37)

Fixed suite, key version, salt and tag trailer extent.

<a name="bundle__cipher_8hpp_1a1b2600f3f37c846ce51bca04d0446f8f"></a>

### `context_budget`

```cpp
std::size_t atlas::asset_crypto::context_budget = std::size_t{64} * 1024
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/asset_crypto/include/atlas/asset_crypto/bundle_cipher.hpp#L39)

Allowance for one bounded OpenSSL cipher context in a ready job.

## Func

<a name="bundle__cipher_8hpp_1a51d02d675fc403dc0021c2185c4d964b"></a>

### `supported`

```cpp
bool atlas::asset_crypto::supported(suite algorithm) noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/asset_crypto/include/atlas/asset_crypto/bundle_cipher.hpp#L74)

Recognize the supported authenticated wire suites.

<a name="bundle__cipher_8hpp_1a8e497c0a71d34b22ac9d1d71cdc98cb6"></a>

### `parse_suite`

```cpp
cipher_result< suite > atlas::asset_crypto::parse_suite(std::string_view name) noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/asset_crypto/include/atlas/asset_crypto/bundle_cipher.hpp#L76)

Read the portable policy spelling of an encryption suite.

<a name="bundle__cipher_8hpp_1ac1a421fcc25c505097332d1da392fe84"></a>

### `suite_name`

```cpp
cipher_result< std::string_view > atlas::asset_crypto::suite_name(suite algorithm) noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/asset_crypto/include/atlas/asset_crypto/bundle_cipher.hpp#L78)

Format the stable policy spelling of a suite.

<a name="bundle__cipher_8hpp_1a888c04ec622c5a060559148d0d4ba06d"></a>

### `fresh_salt`

```cpp
cipher_result< salt > atlas::asset_crypto::fresh_salt() noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/asset_crypto/include/atlas/asset_crypto/bundle_cipher.hpp#L80)

Obtain a fresh random derivation salt.

