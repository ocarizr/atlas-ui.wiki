# atlas::renderer_content::content_result

[Library index](library-renderer_content)

```cpp
template <class T>
struct atlas::renderer_content::content_result
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c02a746d8a62c119bb4d1b93e04ccdc02cfdfd81/libs/renderer_content/include/atlas/renderer_content/loader.hpp#L12)

Callback-owned result survives loader/request destruction while accepted work drains.

## Public Attrib

<a name="structatlas_1_1renderer__content_1_1content__result_1abae99ed2f2a4a07b1748f7a0b80eecd8"></a>

### `cancellation`

```cpp
std::stop_source atlas::renderer_content::content_result< T >::cancellation
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c02a746d8a62c119bb4d1b93e04ccdc02cfdfd81/libs/renderer_content/include/atlas/renderer_content/loader.hpp#L14)

Shared cooperative cancellation signal.

<a name="structatlas_1_1renderer__content_1_1content__result_1ac91051c36bea7b51353d132d3f2218e9"></a>

### `value`

```cpp
T atlas::renderer_content::content_result< T >::value {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c02a746d8a62c119bb4d1b93e04ccdc02cfdfd81/libs/renderer_content/include/atlas/renderer_content/loader.hpp#L15)

Published before the streamer's completion future becomes ready.

