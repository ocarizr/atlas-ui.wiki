# atlas::ui_images::residency_limits

[Library index](library-ui_images)

[Source](https://github.com/ocarizr/atlas-ui/blob/f022f22d80af2b163499d24ac636915bc0f2f232/libs/ui_images/include/atlas/ui_images/image_renderer.hpp#L23)

Native aligned allocations and staging have independent resource_store budgets.

## Public Attrib

<a name="structatlas_1_1ui__images_1_1residency__limits_1ae6ebc502e9ec427c1726223a2a551b3d"></a>

### `max_images`

```cpp
std::size_t atlas::ui_images::residency_limits::max_images = 64
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f022f22d80af2b163499d24ac636915bc0f2f232/libs/ui_images/include/atlas/ui_images/image_renderer.hpp#L25)

Active plus retiring image slots; at most 4096.

<a name="structatlas_1_1ui__images_1_1residency__limits_1a4e8d282c0bb487ce65a1247538e6236e"></a>

### `max_resident_bytes`

```cpp
std::size_t atlas::ui_images::residency_limits::max_resident_bytes =
64ULL * 1024 * 1024
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f022f22d80af2b163499d24ac636915bc0f2f232/libs/ui_images/include/atlas/ui_images/image_renderer.hpp#L26)

Logical RGBA payload, including fallback.

<a name="structatlas_1_1ui__images_1_1residency__limits_1a065aba5ccba6257b9b37a24b387edaef"></a>

### `max_uploads_per_frame`

```cpp
std::size_t atlas::ui_images::residency_limits::max_uploads_per_frame = 4
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f022f22d80af2b163499d24ac636915bc0f2f232/libs/ui_images/include/atlas/ui_images/image_renderer.hpp#L28)

Bound upload admission on the GPU coordinator.

