# atlas::renderer_content::content_request

[Library index](library-renderer_content)

```cpp
template <class T>
class atlas::renderer_content::content_request
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5c07384a6b7cfe6d12b67ce0882121deaa98009b/libs/renderer_content/include/atlas/renderer_content/loader.hpp#L19)

Move-only asynchronous request; destroying it neither waits nor cancels accepted work.

## Public Func

<a name="classatlas_1_1renderer__content_1_1content__request_1afedf1319a6368dcbd9e878e0b7df0446"></a>

### `content_request`

```cpp
atlas::renderer_content::content_request< T >::content_request(std::shared_ptr< content_result< T > > state, std::future< void > completion)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5c07384a6b7cfe6d12b67ce0882121deaa98009b/libs/renderer_content/include/atlas/renderer_content/loader.hpp#L22)

Retain result and callback-completion lifetime.

<a name="classatlas_1_1renderer__content_1_1content__request_1abe0cf12285c5107b2be82e30f570007d"></a>

### `valid`

```cpp
bool atlas::renderer_content::content_request< T >::valid() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5c07384a6b7cfe6d12b67ce0882121deaa98009b/libs/renderer_content/include/atlas/renderer_content/loader.hpp#L27)

Whether completion can still be consumed.

<a name="classatlas_1_1renderer__content_1_1content__request_1af2977956043508b4628652bd00445f5c"></a>

### `ready`

```cpp
bool atlas::renderer_content::content_request< T >::ready() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5c07384a6b7cfe6d12b67ce0882121deaa98009b/libs/renderer_content/include/atlas/renderer_content/loader.hpp#L32)

Nonblocking observation; a ready request may still have failed.

<a name="classatlas_1_1renderer__content_1_1content__request_1aaf03cfc3245146555d9a8bb469a36454"></a>

### `cancel`

```cpp
void atlas::renderer_content::content_request< T >::cancel() noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5c07384a6b7cfe6d12b67ce0882121deaa98009b/libs/renderer_content/include/atlas/renderer_content/loader.hpp#L38)

Request storage cancellation and cooperative decode cancellation.

<a name="classatlas_1_1renderer__content_1_1content__request_1a49420e7bdf9d17b8975c0c5ffe67949a"></a>

### `get`

```cpp
T atlas::renderer_content::content_request< T >::get()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5c07384a6b7cfe6d12b67ce0882121deaa98009b/libs/renderer_content/include/atlas/renderer_content/loader.hpp#L46)

Join and consume once on a coordinator; preserves the original failure.

