# atlas::asset_crypto

[Library index](library-asset_crypto)

[Source](https://github.com/ocarizr/atlas-ui/blob/c4e2ec55c67ceb116b1552be934c9016fe7577f3/libs/asset_crypto/include/atlas/asset_crypto/bundle_cipher.hpp#L14)



- [atlas::asset_crypto::secret](api-asset_crypto-structatlas_1_1asset__crypto_1_1secret)

- [atlas::asset_crypto::bundle_cipher](api-asset_crypto-classatlas_1_1asset__crypto_1_1bundle__cipher)

## Enum

<a name="bundle__cipher_8hpp_1a6a57c8df9399eeab9482d170a35b1bea"></a>

### `suite`

```cpp
suite
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4e2ec55c67ceb116b1552be934c9016fe7577f3/libs/asset_crypto/include/atlas/asset_crypto/bundle_cipher.hpp#L18)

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

## Typedef

<a name="bundle__cipher_8hpp_1a9f7746ae87ac05529f7ddc3a6f425f36"></a>

### `key_id`

```cpp
using atlas::asset_crypto::key_id = std::uint32_t
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4e2ec55c67ceb116b1552be934c9016fe7577f3/libs/asset_crypto/include/atlas/asset_crypto/bundle_cipher.hpp#L30)

Nonzero, immutable project credential version.

<a name="bundle__cipher_8hpp_1aa50b94ab87f1a14418a4b7696e8aa603"></a>

### `salt`

```cpp
using atlas::asset_crypto::salt = std::array<std::byte, 32>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4e2ec55c67ceb116b1552be934c9016fe7577f3/libs/asset_crypto/include/atlas/asset_crypto/bundle_cipher.hpp#L31)

Fresh package derivation salt.

<a name="bundle__cipher_8hpp_1ac7c2fdb2ba113e13fc69100561543765"></a>

### `tag`

```cpp
using atlas::asset_crypto::tag = std::array<std::byte, 16>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4e2ec55c67ceb116b1552be934c9016fe7577f3/libs/asset_crypto/include/atlas/asset_crypto/bundle_cipher.hpp#L32)

Complete AEAD authentication tag.

<a name="bundle__cipher_8hpp_1a584facb3eaee09394c924f34d13c19cc"></a>

### `key_provider`

```cpp
using atlas::asset_crypto::key_provider = std::function<std::shared_ptr<const secret>(key_id)>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4e2ec55c67ceb116b1552be934c9016fe7577f3/libs/asset_crypto/include/atlas/asset_crypto/bundle_cipher.hpp#L56)

The caller supplies keys from outside the bundle and binds this callback to the project.

## Var

<a name="bundle__cipher_8hpp_1a347d8a9331de3218c1df644287abd0db"></a>

### `tag_bytes`

```cpp
std::size_t atlas::asset_crypto::tag_bytes = std::tuple_size_v<tag>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4e2ec55c67ceb116b1552be934c9016fe7577f3/libs/asset_crypto/include/atlas/asset_crypto/bundle_cipher.hpp#L34)

Full authentication tag length on wire.

<a name="bundle__cipher_8hpp_1a2e3820768c7b359b4b9d8709580de05b"></a>

### `trailer_bytes`

```cpp
std::size_t atlas::asset_crypto::trailer_bytes = 8 + std::tuple_size_v<salt> + tag_bytes
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4e2ec55c67ceb116b1552be934c9016fe7577f3/libs/asset_crypto/include/atlas/asset_crypto/bundle_cipher.hpp#L36)

Fixed suite, key version, salt and tag trailer extent.

<a name="bundle__cipher_8hpp_1a1b2600f3f37c846ce51bca04d0446f8f"></a>

### `context_budget`

```cpp
std::size_t atlas::asset_crypto::context_budget = std::size_t{64} * 1024
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4e2ec55c67ceb116b1552be934c9016fe7577f3/libs/asset_crypto/include/atlas/asset_crypto/bundle_cipher.hpp#L38)

Allowance for one bounded OpenSSL cipher context in a ready job.

## Func

<a name="bundle__cipher_8hpp_1a51d02d675fc403dc0021c2185c4d964b"></a>

### `supported`

```cpp
bool atlas::asset_crypto::supported(suite algorithm) noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4e2ec55c67ceb116b1552be934c9016fe7577f3/libs/asset_crypto/include/atlas/asset_crypto/bundle_cipher.hpp#L59)

Recognize the supported authenticated wire suites.

<a name="bundle__cipher_8hpp_1aeb4b04b45f726a0b17753c0b316b52c0"></a>

### `parse_suite`

```cpp
suite atlas::asset_crypto::parse_suite(std::string_view name)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4e2ec55c67ceb116b1552be934c9016fe7577f3/libs/asset_crypto/include/atlas/asset_crypto/bundle_cipher.hpp#L61)

Read the portable policy spelling of an encryption suite.

<a name="bundle__cipher_8hpp_1a617b6ac731bb855468e490e4a6b6461e"></a>

### `suite_name`

```cpp
std::string_view atlas::asset_crypto::suite_name(suite algorithm)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4e2ec55c67ceb116b1552be934c9016fe7577f3/libs/asset_crypto/include/atlas/asset_crypto/bundle_cipher.hpp#L63)

Format the stable policy spelling of a suite.

<a name="bundle__cipher_8hpp_1a6ff91c3782bf38bfe95680c6bb2fea82"></a>

### `fresh_salt`

```cpp
salt atlas::asset_crypto::fresh_salt()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4e2ec55c67ceb116b1552be934c9016fe7577f3/libs/asset_crypto/include/atlas/asset_crypto/bundle_cipher.hpp#L65)

Obtain a fresh random derivation salt.

