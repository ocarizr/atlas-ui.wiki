# atlas::ui_images::image_cache_statistics

[Library index](library-ui_images)

[Source](https://github.com/ocarizr/atlas-ui/blob/f022f22d80af2b163499d24ac636915bc0f2f232/libs/ui_images/include/atlas/ui_images/image_cache.hpp#L51)

The budget ledger outlives the cache while accepted work/frames retain leases.

## Public Attrib

<a name="structatlas_1_1ui__images_1_1image__cache__statistics_1a7c5a1f17619a38e3cdbf294d701b3a74"></a>

### `images`

```cpp
std::size_t atlas::ui_images::image_cache_statistics::images = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f022f22d80af2b163499d24ac636915bc0f2f232/libs/ui_images/include/atlas/ui_images/image_cache.hpp#L53)

Current owner-visible request entries.

<a name="structatlas_1_1ui__images_1_1image__cache__statistics_1a6dab6176bc8ef98237fa5cd40ed79031"></a>

### `reserved_bytes`

```cpp
std::size_t atlas::ui_images::image_cache_statistics::reserved_bytes = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f022f22d80af2b163499d24ac636915bc0f2f232/libs/ui_images/include/atlas/ui_images/image_cache.hpp#L54)

Includes accepted jobs and old snapshots after release.

<a name="structatlas_1_1ui__images_1_1image__cache__statistics_1a5eb291e2b47e15c162e85363fe708424"></a>

### `peak_reserved_bytes`

```cpp
std::size_t atlas::ui_images::image_cache_statistics::peak_reserved_bytes = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f022f22d80af2b163499d24ac636915bc0f2f232/libs/ui_images/include/atlas/ui_images/image_cache.hpp#L55)

Requested-byte high-water mark, not process RSS.

