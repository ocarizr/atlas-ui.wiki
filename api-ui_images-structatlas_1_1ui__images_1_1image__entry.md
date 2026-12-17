# atlas::ui_images::image_entry

[Library index](library-ui_images)

[Source](https://github.com/ocarizr/atlas-ui/blob/19f5d67de0d532597144a7908d93982feee37331/libs/ui_images/include/atlas/ui_images/image_cache.hpp#L20)

Immutable snapshots copy metadata, never decoded pixel buffers.

## Public Attrib

<a name="structatlas_1_1ui__images_1_1image__entry_1a42c9858fef79a569aa6d99f2e7cefe84"></a>

### `key`

```cpp
std::uint64_t atlas::ui_images::image_entry::key = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/19f5d67de0d532597144a7908d93982feee37331/libs/ui_images/include/atlas/ui_images/image_cache.hpp#L22)

Opaque process-unique positive paint texture key.

<a name="structatlas_1_1ui__images_1_1image__entry_1adf70cc6b136023ece47056c56c513d2d"></a>

### `status`

```cpp
image_status atlas::ui_images::image_entry::status = image_status::pending
```

[Source](https://github.com/ocarizr/atlas-ui/blob/19f5d67de0d532597144a7908d93982feee37331/libs/ui_images/include/atlas/ui_images/image_cache.hpp#L23)

Captured state at this boundary.

<a name="structatlas_1_1ui__images_1_1image__entry_1ad70edccf18feebeb5589326867c44bdb"></a>

### `pixels`

```cpp
std::shared_ptr<const renderer_content::image_data> atlas::ui_images::image_entry::pixels
```

[Source](https://github.com/ocarizr/atlas-ui/blob/19f5d67de0d532597144a7908d93982feee37331/libs/ui_images/include/atlas/ui_images/image_cache.hpp#L24)

Budget-charged shared storage.

<a name="structatlas_1_1ui__images_1_1image__entry_1a452ec691f805780b6aa2727de8162eaa"></a>

### `error`

```cpp
std::exception_ptr atlas::ui_images::image_entry::error
```

[Source](https://github.com/ocarizr/atlas-ui/blob/19f5d67de0d532597144a7908d93982feee37331/libs/ui_images/include/atlas/ui_images/image_cache.hpp#L25)

Set only for failed acquisition/preparation.

