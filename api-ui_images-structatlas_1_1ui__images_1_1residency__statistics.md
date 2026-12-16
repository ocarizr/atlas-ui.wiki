# atlas::ui_images::residency_statistics

[Library index](library-ui_images)

[Source](https://github.com/ocarizr/atlas-ui/blob/71ca0098b518a51deef2ddee2c29d2a96df0ac28/libs/ui_images/include/atlas/ui_images/image_renderer.hpp#L50)

Never a GPU heap-reservation or process-memory measurement.

## Public Attrib

<a name="structatlas_1_1ui__images_1_1residency__statistics_1ac78b66aaf4113498a9b4c4816ee3c146"></a>

### `images`

```cpp
std::size_t atlas::ui_images::residency_statistics::images = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/71ca0098b518a51deef2ddee2c29d2a96df0ac28/libs/ui_images/include/atlas/ui_images/image_renderer.hpp#L52)

Active and retiring upload owners.

<a name="structatlas_1_1ui__images_1_1residency__statistics_1acc0cf28fd55294fb68c192ac90e70ff4"></a>

### `resident_bytes`

```cpp
std::size_t atlas::ui_images::residency_statistics::resident_bytes = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/71ca0098b518a51deef2ddee2c29d2a96df0ac28/libs/ui_images/include/atlas/ui_images/image_renderer.hpp#L53)

Charged logical payload, including in-flight retirement.

<a name="structatlas_1_1ui__images_1_1residency__statistics_1abe5199a7c9e0a8ad5e99dfaa23d71b29"></a>

### `peak_resident_bytes`

```cpp
std::size_t atlas::ui_images::residency_statistics::peak_resident_bytes = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/71ca0098b518a51deef2ddee2c29d2a96df0ac28/libs/ui_images/include/atlas/ui_images/image_renderer.hpp#L54)

Highest logical payload charge.

<a name="structatlas_1_1ui__images_1_1residency__statistics_1a426005e61b5ad4e575f8bf4166590464"></a>

### `deferred`

```cpp
std::size_t atlas::ui_images::residency_statistics::deferred = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/71ca0098b518a51deef2ddee2c29d2a96df0ac28/libs/ui_images/include/atlas/ui_images/image_renderer.hpp#L55)

Current frame images waiting for quota/admission.

<a name="structatlas_1_1ui__images_1_1residency__statistics_1a8325216838be090c03125c2d6c8646be"></a>

### `failed`

```cpp
std::size_t atlas::ui_images::residency_statistics::failed = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/71ca0098b518a51deef2ddee2c29d2a96df0ac28/libs/ui_images/include/atlas/ui_images/image_renderer.hpp#L56)

Current retained upload failures, rendered with the fallback.

<a name="structatlas_1_1ui__images_1_1residency__statistics_1a8bb623b73a584e894bc43842560728b0"></a>

### `drawn_images`

```cpp
std::size_t atlas::ui_images::residency_statistics::drawn_images = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/71ca0098b518a51deef2ddee2c29d2a96df0ac28/libs/ui_images/include/atlas/ui_images/image_renderer.hpp#L57)

Resident image bindings used by the last successful submit.

