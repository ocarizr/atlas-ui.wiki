# atlas::renderer_content::content_request

[Library index](library-renderer_content)

```cpp
template <class T>
class atlas::renderer_content::content_request
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/renderer_content/include/atlas/renderer_content/loader.hpp#L21)

Move-only asynchronous request; destroying it neither waits nor cancels accepted work.

## Public Func

<a name="classatlas_1_1renderer__content_1_1content__request_1aa7e23683aab158428614134bc4c2a247"></a>

### `content_request`

```cpp
atlas::renderer_content::content_request< T >::content_request(std::shared_ptr< content_result< T > > state, streaming::read_ticket completion)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/renderer_content/include/atlas/renderer_content/loader.hpp#L24)

Retain result and callback-completion lifetime.

<a name="classatlas_1_1renderer__content_1_1content__request_1abe0cf12285c5107b2be82e30f570007d"></a>

### `valid`

```cpp
bool atlas::renderer_content::content_request< T >::valid() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/renderer_content/include/atlas/renderer_content/loader.hpp#L29)

Whether completion can still be consumed.

<a name="classatlas_1_1renderer__content_1_1content__request_1af2977956043508b4628652bd00445f5c"></a>

### `ready`

```cpp
bool atlas::renderer_content::content_request< T >::ready() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/renderer_content/include/atlas/renderer_content/loader.hpp#L34)

Nonblocking observation; a ready request may still have failed.

<a name="classatlas_1_1renderer__content_1_1content__request_1a527b8ac60ee37fddf55eea7dba2bc0f5"></a>

### `outcome`

```cpp
std::optional< streaming::read_outcome > atlas::renderer_content::content_request< T >::outcome() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/renderer_content/include/atlas/renderer_content/loader.hpp#L40)

Poll acquisition and decode independently without joining the callback.

<a name="classatlas_1_1renderer__content_1_1content__request_1aaf03cfc3245146555d9a8bb469a36454"></a>

### `cancel`

```cpp
void atlas::renderer_content::content_request< T >::cancel() noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/renderer_content/include/atlas/renderer_content/loader.hpp#L45)

Request storage cancellation and cooperative decode cancellation.

<a name="classatlas_1_1renderer__content_1_1content__request_1a49420e7bdf9d17b8975c0c5ffe67949a"></a>

### `get`

```cpp
T atlas::renderer_content::content_request< T >::get()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/renderer_content/include/atlas/renderer_content/loader.hpp#L53)

Consume once on a coordinator. Empty or moved-from requests return an empty value.

