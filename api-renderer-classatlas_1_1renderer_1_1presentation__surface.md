# atlas::renderer::presentation_surface

[Library index](library-renderer)

[Source](https://github.com/ocarizr/atlas-ui/blob/45f22a86b625458f8e464f73ae55a3c286e5540b/libs/renderer/include/atlas/renderer/renderer.hpp#L188)

Native swapchain whose lifetime retains both device and window implementations.

## Public Func

<a name="classatlas_1_1renderer_1_1presentation__surface_1ac7ce401c69e4f7bcdbd71e48596c6846"></a>

### `presentation_surface`

```cpp
atlas::renderer::presentation_surface::presentation_surface(device &graphics, window::window &target, surface_options options={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/45f22a86b625458f8e464f73ae55a3c286e5540b/libs/renderer/include/atlas/renderer/renderer.hpp#L192)

Create presentation storage while retaining both native device and window lifetimes.

<a name="classatlas_1_1renderer_1_1presentation__surface_1a80f77faee29bf7d48fc9b35ecbbaa2eb"></a>

### `presentation_surface`

```cpp
atlas::renderer::presentation_surface::presentation_surface(device &graphics, const window::presentation_target &target, surface_options options={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/45f22a86b625458f8e464f73ae55a3c286e5540b/libs/renderer/include/atlas/renderer/renderer.hpp#L193)

Main keeps the leased window alive and pumping.

<a name="classatlas_1_1renderer_1_1presentation__surface_1a6da233c9d6ea29b8383d10bbd2cfbaf8"></a>

### `~presentation_surface`

```cpp
atlas::renderer::presentation_surface::~presentation_surface()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/45f22a86b625458f8e464f73ae55a3c286e5540b/libs/renderer/include/atlas/renderer/renderer.hpp#L196)

Drain before releasing backbuffers.

<a name="classatlas_1_1renderer_1_1presentation__surface_1a16868dcb2f9ccff760d539e92e410750"></a>

### `presentation_surface`

```cpp
atlas::renderer::presentation_surface::presentation_surface(const presentation_surface &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/45f22a86b625458f8e464f73ae55a3c286e5540b/libs/renderer/include/atlas/renderer/renderer.hpp#L198)

Preserve unique, thread-affine ownership; copying is forbidden.

<a name="classatlas_1_1renderer_1_1presentation__surface_1af77e9555fb3e1596d9b1ebbcca3d27b6"></a>

### `operator=`

```cpp
presentation_surface & atlas::renderer::presentation_surface::operator=(const presentation_surface &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/45f22a86b625458f8e464f73ae55a3c286e5540b/libs/renderer/include/atlas/renderer/renderer.hpp#L200)

Preserve unique, thread-affine ownership; copying is forbidden.

<a name="classatlas_1_1renderer_1_1presentation__surface_1ac8689a52568cf95c868665cd25d9cd24"></a>

### `resize`

```cpp
void atlas::renderer::presentation_surface::resize(surface_extent extent)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/45f22a86b625458f8e464f73ae55a3c286e5540b/libs/renderer/include/atlas/renderer/renderer.hpp#L201)

Drain only when changing a nonzero backing extent.

<a name="classatlas_1_1renderer_1_1presentation__surface_1aae5f1a8386ab4fd88eb00f9e586de825"></a>

### `render_frame`

```cpp
frame_result atlas::renderer::presentation_surface::render_frame(const frame_description &frame={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/45f22a86b625458f8e464f73ae55a3c286e5540b/libs/renderer/include/atlas/renderer/renderer.hpp#L202)

Submit on the owner thread.

<a name="classatlas_1_1renderer_1_1presentation__surface_1a48ffc2d90ebba88bda06157e62feff41"></a>

### `present`

```cpp
frame_result atlas::renderer::presentation_surface::present(resource_store &resources, resource_handle< texture_tag > source)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/45f22a86b625458f8e464f73ae55a3c286e5540b/libs/renderer/include/atlas/renderer/renderer.hpp#L204)

Copy a matching RGBA target to the swapchain.

<a name="classatlas_1_1renderer_1_1presentation__surface_1a1d539b0de95784d88f4f72c9ebaceaf8"></a>

### `readback_last_frame`

```cpp
frame_image atlas::renderer::presentation_surface::readback_last_frame()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/45f22a86b625458f8e464f73ae55a3c286e5540b/libs/renderer/include/atlas/renderer/renderer.hpp#L207)

Blocking diagnostic operation, not a production frame path.

<a name="classatlas_1_1renderer_1_1presentation__surface_1a723309471a62b5013f6b4c22c7d95407"></a>

### `submitted_frames`

```cpp
std::uint64_t atlas::renderer::presentation_surface::submitted_frames() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/45f22a86b625458f8e464f73ae55a3c286e5540b/libs/renderer/include/atlas/renderer/renderer.hpp#L209)

Count executed graphics frames, excluding readback commands.

