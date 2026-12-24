# atlas::asset_crypto::bundle_cipher

[Library index](library-asset_crypto)

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/asset_crypto/include/atlas/asset_crypto/bundle_cipher.hpp#L83)

Immutable package-local key. Each operation creates its own EVP context.

## Public Static Func

<a name="classatlas_1_1asset__crypto_1_1bundle__cipher_1ab59081f8e4c187527d530418dd1b9b8d"></a>

### `create`

```cpp
static cipher_result< std::unique_ptr< bundle_cipher > > atlas::asset_crypto::bundle_cipher::create(suite algorithm, const secret &key, const salt &package_salt, key_id id) noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/asset_crypto/include/atlas/asset_crypto/bundle_cipher.hpp#L88)

Derive a package-local subkey from a provisioned version.

## Public Func

<a name="classatlas_1_1asset__crypto_1_1bundle__cipher_1aeddd99df6f35e6cd65236c48ecc63949"></a>

### `~bundle_cipher`

```cpp
atlas::asset_crypto::bundle_cipher::~bundle_cipher()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/asset_crypto/include/atlas/asset_crypto/bundle_cipher.hpp#L90)

Erase the owned derived key.

<a name="classatlas_1_1asset__crypto_1_1bundle__cipher_1a875b7666effc69a39748a672a5dba3b5"></a>

### `bundle_cipher`

```cpp
atlas::asset_crypto::bundle_cipher::bundle_cipher(const bundle_cipher &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/asset_crypto/include/atlas/asset_crypto/bundle_cipher.hpp#L92)

Keep each cipher object tied to one owner.

<a name="classatlas_1_1asset__crypto_1_1bundle__cipher_1a8af2a9e5477fee743f92c31dcd7461b1"></a>

### `operator=`

```cpp
bundle_cipher & atlas::asset_crypto::bundle_cipher::operator=(const bundle_cipher &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/asset_crypto/include/atlas/asset_crypto/bundle_cipher.hpp#L94)

Prevent replacing the sensitive state through assignment.

<a name="classatlas_1_1asset__crypto_1_1bundle__cipher_1a8d63b28423a7de2c99f776d78bc96e3c"></a>

### `seal`

```cpp
cipher_result< tag > atlas::asset_crypto::bundle_cipher::seal(std::uint64_t counter, std::span< const std::byte > metadata, std::span< std::byte > payload) const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/asset_crypto/include/atlas/asset_crypto/bundle_cipher.hpp#L97)

Encrypt a private buffer with a counter never previously used by this derived key.

<a name="classatlas_1_1asset__crypto_1_1bundle__cipher_1afe804cf9e327958b8d41016b76613316"></a>

### `open`

```cpp
cipher_result< void > atlas::asset_crypto::bundle_cipher::open(std::uint64_t counter, std::span< const std::byte > metadata, std::span< std::byte > payload, tag proof) const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/asset_crypto/include/atlas/asset_crypto/bundle_cipher.hpp#L102)

Authenticate and decrypt a private buffer. Erase it on failure.

