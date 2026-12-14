# atlas::renderer::resource_handle

[Library index](library-renderer)

```cpp
template <class Tag>
struct atlas::renderer::resource_handle
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/renderer/include/atlas/renderer/resources.hpp#L22)

Generational resource identity declaration.

Opaque store-local identity; stale generations and foreign owners are rejected.

## Public Attrib

<a name="structatlas_1_1renderer_1_1resource__handle_1ac7e42b1a5bb66d30a558c13bee7fbd30"></a>

### `owner`

```cpp
std::uint64_t atlas::renderer::resource_handle< Tag >::owner = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/renderer/include/atlas/renderer/resources.hpp#L24)

Resource-store provenance.

<a name="structatlas_1_1renderer_1_1resource__handle_1ab48b2db29649009f559b5d833729f588"></a>

### `index`

```cpp
std::uint32_t atlas::renderer::resource_handle< Tag >::index = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/renderer/include/atlas/renderer/resources.hpp#L25)

Internal slot, not a native descriptor address.

<a name="structatlas_1_1renderer_1_1resource__handle_1aefe47e2c96cc4b6dcbe0efad25dbf270"></a>

### `generation`

```cpp
std::uint64_t atlas::renderer::resource_handle< Tag >::generation = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/renderer/include/atlas/renderer/resources.hpp#L26)

Slot lifetime, advanced only after safe reclamation.

## Public Func

<a name="structatlas_1_1renderer_1_1resource__handle_1a05c4b288baf7ab9ea1a57e521021ee89"></a>

### `operator==`

```cpp
bool atlas::renderer::resource_handle< Tag >::operator==(const resource_handle &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/renderer/include/atlas/renderer/resources.hpp#L27)

Compare complete identity.

