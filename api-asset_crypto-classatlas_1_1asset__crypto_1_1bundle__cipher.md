# atlas::asset_crypto::bundle_cipher

[Library index](library-asset_crypto)

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/asset_crypto/include/atlas/asset_crypto/bundle_cipher.hpp#L68)

Immutable package-local key. Each operation creates its own EVP context.

## Public Func

<a name="classatlas_1_1asset__crypto_1_1bundle__cipher_1aeec27e3cb1031f979d8fa49db8b1babd"></a>

### `bundle_cipher`

```cpp
atlas::asset_crypto::bundle_cipher::bundle_cipher(suite algorithm, const secret &key, const salt &package_salt, key_id id)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/asset_crypto/include/atlas/asset_crypto/bundle_cipher.hpp#L72)

Derive a package-local subkey from a provisioned version.

<a name="classatlas_1_1asset__crypto_1_1bundle__cipher_1aeddd99df6f35e6cd65236c48ecc63949"></a>

### `~bundle_cipher`

```cpp
atlas::asset_crypto::bundle_cipher::~bundle_cipher()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/asset_crypto/include/atlas/asset_crypto/bundle_cipher.hpp#L74)

Erase the owned derived key.

<a name="classatlas_1_1asset__crypto_1_1bundle__cipher_1a875b7666effc69a39748a672a5dba3b5"></a>

### `bundle_cipher`

```cpp
atlas::asset_crypto::bundle_cipher::bundle_cipher(const bundle_cipher &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/asset_crypto/include/atlas/asset_crypto/bundle_cipher.hpp#L76)

Keep each cipher object tied to one owner.

<a name="classatlas_1_1asset__crypto_1_1bundle__cipher_1a8af2a9e5477fee743f92c31dcd7461b1"></a>

### `operator=`

```cpp
bundle_cipher & atlas::asset_crypto::bundle_cipher::operator=(const bundle_cipher &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/asset_crypto/include/atlas/asset_crypto/bundle_cipher.hpp#L78)

Prevent replacing the sensitive state through assignment.

<a name="classatlas_1_1asset__crypto_1_1bundle__cipher_1ac11be8740e6c9b4bb622de9371432a4a"></a>

### `seal`

```cpp
tag atlas::asset_crypto::bundle_cipher::seal(std::uint64_t counter, std::span< const std::byte > metadata, std::span< std::byte > payload) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/asset_crypto/include/atlas/asset_crypto/bundle_cipher.hpp#L81)

Encrypt a private buffer with a counter never previously used by this derived key.

<a name="classatlas_1_1asset__crypto_1_1bundle__cipher_1a5392faafb2eb462f46988e2d5868fd0e"></a>

### `open`

```cpp
void atlas::asset_crypto::bundle_cipher::open(std::uint64_t counter, std::span< const std::byte > metadata, std::span< std::byte > payload, tag proof) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/asset_crypto/include/atlas/asset_crypto/bundle_cipher.hpp#L85)

Authenticate and decrypt a private buffer. Erase it on failure.

