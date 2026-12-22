# atlas::ui_images::image_cache_limits

[Library index](library-ui_images)

[Source](https://github.com/ocarizr/atlas-ui/blob/fd31eca2f0b4cce4cbc9eb4d0567be06717c8cd3/libs/ui_images/include/atlas/ui_images/image_cache.hpp#L44)

Encoded bytes and codec scratch remain governed by streamer/decoder contracts.

## Public Attrib

<a name="structatlas_1_1ui__images_1_1image__cache__limits_1a1f1af1b37ecfab81c1072ff7e667f4b2"></a>

### `max_images`

```cpp
std::size_t atlas::ui_images::image_cache_limits::max_images = 64
```

[Source](https://github.com/ocarizr/atlas-ui/blob/fd31eca2f0b4cce4cbc9eb4d0567be06717c8cd3/libs/ui_images/include/atlas/ui_images/image_cache.hpp#L46)

Live request entries, at most 4096.

<a name="structatlas_1_1ui__images_1_1image__cache__limits_1a0177e8049991496ad9f8652fa2d016b9"></a>

### `max_decoded_bytes`

```cpp
std::size_t atlas::ui_images::image_cache_limits::max_decoded_bytes =
64ULL * 1024 * 1024
```

[Source](https://github.com/ocarizr/atlas-ui/blob/fd31eca2f0b4cce4cbc9eb4d0567be06717c8cd3/libs/ui_images/include/atlas/ui_images/image_cache.hpp#L47)

Pending reservations plus retained pixels.

