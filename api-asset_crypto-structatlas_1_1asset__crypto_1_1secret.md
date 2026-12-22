# atlas::asset_crypto::secret

[Library index](library-asset_crypto)

[Source](https://github.com/ocarizr/atlas-ui/blob/e645b366565e5da2d874fe644269752527de69f0/libs/asset_crypto/include/atlas/asset_crypto/bundle_cipher.hpp#L41)

Project-scoped input key material. Destroying it erases the owned bytes.

## Public Attrib

<a name="structatlas_1_1asset__crypto_1_1secret_1aa27170f93efff77252abd3fe610a4691"></a>

### `bytes`

```cpp
std::array<std::byte, 32> atlas::asset_crypto::secret::bytes {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e645b366565e5da2d874fe644269752527de69f0/libs/asset_crypto/include/atlas/asset_crypto/bundle_cipher.hpp#L44)

Random project-scoped bytes supplied by the host.

## Public Func

<a name="structatlas_1_1asset__crypto_1_1secret_1a28bf2f49a46f021d213ccd7a03a0275f"></a>

### `secret`

```cpp
atlas::asset_crypto::secret::secret()=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e645b366565e5da2d874fe644269752527de69f0/libs/asset_crypto/include/atlas/asset_crypto/bundle_cipher.hpp#L46)

Start with an empty buffer for external provisioning.

<a name="structatlas_1_1asset__crypto_1_1secret_1a682c9ffdbd87801adfb84d30cecf0bbe"></a>

### `~secret`

```cpp
atlas::asset_crypto::secret::~secret()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e645b366565e5da2d874fe644269752527de69f0/libs/asset_crypto/include/atlas/asset_crypto/bundle_cipher.hpp#L48)

Erase owned bytes when the last owner releases the secret.

<a name="structatlas_1_1asset__crypto_1_1secret_1a0b6ee6e0e3bff7a162ca0c5875f101df"></a>

### `secret`

```cpp
atlas::asset_crypto::secret::secret(const secret &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e645b366565e5da2d874fe644269752527de69f0/libs/asset_crypto/include/atlas/asset_crypto/bundle_cipher.hpp#L50)

Require explicit ownership of sensitive bytes.

<a name="structatlas_1_1asset__crypto_1_1secret_1a4d4d0c46c8f0f7f52a6b027ad3d71168"></a>

### `operator=`

```cpp
secret & atlas::asset_crypto::secret::operator=(const secret &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e645b366565e5da2d874fe644269752527de69f0/libs/asset_crypto/include/atlas/asset_crypto/bundle_cipher.hpp#L52)

Prevent implicit duplication of sensitive bytes.

