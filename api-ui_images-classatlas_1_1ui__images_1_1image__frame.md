# atlas::ui_images::image_frame

[Library index](library-ui_images)

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/ui_images/include/atlas/ui_images/image_cache.hpp#L33)

Safe synchronized main/render handoff; old frames retain their own decoded leases.

## Public Func

<a name="classatlas_1_1ui__images_1_1image__frame_1a0306641a24db9b687bef1b2f6a571268"></a>

### `image_frame`

```cpp
atlas::ui_images::image_frame::image_frame()=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/ui_images/include/atlas/ui_images/image_cache.hpp#L36)

Empty frame.

<a name="classatlas_1_1ui__images_1_1image__frame_1a5ee4f3ac76c7849e599687ad018b1259"></a>

### `entries`

```cpp
std::span< const image_entry > atlas::ui_images::image_frame::entries() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/ui_images/include/atlas/ui_images/image_cache.hpp#L37)

Stable snapshot values.

<a name="classatlas_1_1ui__images_1_1image__frame_1a338efd37cd458927b5dc32e7f56378ee"></a>

### `find`

```cpp
const image_entry * atlas::ui_images::image_frame::find(std::uint64_t key) const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/ui_images/include/atlas/ui_images/image_cache.hpp#L38)

Null for absent keys.

