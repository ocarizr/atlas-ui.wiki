# atlas::ui_images::frame_payload

[Library index](library-ui_images)

[Source](https://github.com/ocarizr/atlas-ui/blob/c4142edda8f29505f116ab2d2948daf3cb31f4c0/libs/ui_images/include/atlas/ui_images/image_renderer.hpp#L11)

No native objects are destroyed on the handoff thread.

## Public Attrib

<a name="classatlas_1_1ui__images_1_1frame__payload_1ad3fad67070b3e3996a04396e1994405a"></a>

### `paint`

```cpp
const ui::paint_snapshot atlas::ui_images::frame_payload::paint
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4142edda8f29505f116ab2d2948daf3cb31f4c0/libs/ui_images/include/atlas/ui_images/image_renderer.hpp#L34)

Ordered geometry.

<a name="classatlas_1_1ui__images_1_1frame__payload_1a8108cb6967b2aa43bbed651e9e0b310b"></a>

### `images`

```cpp
const image_frame atlas::ui_images::frame_payload::images
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4142edda8f29505f116ab2d2948daf3cb31f4c0/libs/ui_images/include/atlas/ui_images/image_renderer.hpp#L35)

Image states corresponding to the submitted UI.

## Public Func

<a name="classatlas_1_1ui__images_1_1frame__payload_1a55162572fc6172c8564cb4b30e46603c"></a>

### `frame_payload`

```cpp
atlas::ui_images::frame_payload::frame_payload(ui::paint_snapshot paint, image_frame images)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4142edda8f29505f116ab2d2948daf3cb31f4c0/libs/ui_images/include/atlas/ui_images/image_renderer.hpp#L14)

Retain immutable CPU values and decoded leases through render consumption.

<a name="classatlas_1_1ui__images_1_1frame__payload_1a288ed28dcd03a9e80bada6e7ca16ed99"></a>

### `frame_payload`

```cpp
atlas::ui_images::frame_payload::frame_payload(ui::layout_rect viewport, std::vector< ui::paint_quad > quads)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4142edda8f29505f116ab2d2948daf3cb31f4c0/libs/ui_images/include/atlas/ui_images/image_renderer.hpp#L19)

Retain geometry composed across several Flow regions.

<a name="classatlas_1_1ui__images_1_1frame__payload_1aced86e458872339c937a0430cd88634a"></a>

### `geometry`

```cpp
ui_renderer::paint_list atlas::ui_images::frame_payload::geometry() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4142edda8f29505f116ab2d2948daf3cb31f4c0/libs/ui_images/include/atlas/ui_images/image_renderer.hpp#L24)

Borrow immutable geometry for one GPU submission.

