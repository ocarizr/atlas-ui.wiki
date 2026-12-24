# atlas::renderer

[Library index](library-renderer)

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/renderer/include/atlas/renderer/passes.hpp#L11)



- [atlas::renderer::buffer_description](api-renderer-structatlas_1_1renderer_1_1buffer__description)

- [atlas::renderer::color_attachment](api-renderer-structatlas_1_1renderer_1_1color__attachment)

- [atlas::renderer::completion_token](api-renderer-structatlas_1_1renderer_1_1completion__token)

- [atlas::renderer::depth_attachment](api-renderer-structatlas_1_1renderer_1_1depth__attachment)

- [atlas::renderer::device](api-renderer-classatlas_1_1renderer_1_1device)

- [atlas::renderer::device_info](api-renderer-structatlas_1_1renderer_1_1device__info)

- [atlas::renderer::device_lost](api-renderer-classatlas_1_1renderer_1_1device__lost)

- [atlas::renderer::device_options](api-renderer-structatlas_1_1renderer_1_1device__options)

- [atlas::renderer::device_status](api-renderer-structatlas_1_1renderer_1_1device__status)

- [atlas::renderer::draw_packet](api-renderer-structatlas_1_1renderer_1_1draw__packet)

- [atlas::renderer::frame_description](api-renderer-structatlas_1_1renderer_1_1frame__description)

- [atlas::renderer::frame_image](api-renderer-structatlas_1_1renderer_1_1frame__image)

- [atlas::renderer::frame_plan](api-renderer-classatlas_1_1renderer_1_1frame__plan)

- [atlas::renderer::gpu_timing_statistics](api-renderer-structatlas_1_1renderer_1_1gpu__timing__statistics)

- [atlas::renderer::pass_description](api-renderer-structatlas_1_1renderer_1_1pass__description)

- [atlas::renderer::pass_limits](api-renderer-structatlas_1_1renderer_1_1pass__limits)

- [atlas::renderer::pass_renderer](api-renderer-classatlas_1_1renderer_1_1pass__renderer)

- [atlas::renderer::pipeline_description](api-renderer-structatlas_1_1renderer_1_1pipeline__description)

- [atlas::renderer::pixel_constant](api-renderer-structatlas_1_1renderer_1_1pixel__constant)

- [atlas::renderer::pixel_rectangle](api-renderer-structatlas_1_1renderer_1_1pixel__rectangle)

- [atlas::renderer::pixel_viewport](api-renderer-structatlas_1_1renderer_1_1pixel__viewport)

- [atlas::renderer::presentation_surface](api-renderer-classatlas_1_1renderer_1_1presentation__surface)

- [atlas::renderer::recording_executor](api-renderer-classatlas_1_1renderer_1_1recording__executor)

- [atlas::renderer::recording_options](api-renderer-structatlas_1_1renderer_1_1recording__options)

- [atlas::renderer::recording_statistics](api-renderer-structatlas_1_1renderer_1_1recording__statistics)

- [atlas::renderer::recording_task](api-renderer-classatlas_1_1renderer_1_1recording__task)

- [atlas::renderer::resource_handle](api-renderer-structatlas_1_1renderer_1_1resource__handle)

- [atlas::renderer::resource_limits](api-renderer-structatlas_1_1renderer_1_1resource__limits)

- [atlas::renderer::resource_statistics](api-renderer-structatlas_1_1renderer_1_1resource__statistics)

- [atlas::renderer::resource_store](api-renderer-classatlas_1_1renderer_1_1resource__store)

- [atlas::renderer::resource_upload](api-renderer-structatlas_1_1renderer_1_1resource__upload)

- [atlas::renderer::surface_extent](api-renderer-structatlas_1_1renderer_1_1surface__extent)

- [atlas::renderer::surface_options](api-renderer-structatlas_1_1renderer_1_1surface__options)

- [atlas::renderer::texture_description](api-renderer-structatlas_1_1renderer_1_1texture__description)

- [atlas::renderer::vertex](api-renderer-structatlas_1_1renderer_1_1vertex)

## Enum

<a name="passes_8hpp_1a73872c8013a0a7850fdf250d318dfa14"></a>

### `shader_program`

```cpp
shader_program
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/renderer/include/atlas/renderer/passes.hpp#L21)

Builtin shaders or caller-provided in-memory HLSL using the same ABI.

<a name="passes_8hpp_1a73872c8013a0a7850fdf250d318dfa14a028f0749e1b6a005abdfb9a3975d8c32"></a>

#### `colored`

Interpolated vertex color.

<a name="passes_8hpp_1a73872c8013a0a7850fdf250d318dfa14acf9bfa738ea86237a1bbc5c6373daa82"></a>

#### `textured`

Texture multiplied by interpolated color.

<a name="passes_8hpp_1a73872c8013a0a7850fdf250d318dfa14a8b9035807842a4e4dbe009f3f1478127"></a>

#### `custom`

Trusted HLSL using the documented draw and material bindings.

<a name="passes_8hpp_1a73872c8013a0a7850fdf250d318dfa14a60634baf959aec6391362acabaf1adef"></a>

#### `coverage`

R8 linear coverage modulates glyph or mask opacity.

<a name="passes_8hpp_1a9f0a8f1609379441d8eb7b677745ace3"></a>

### `blend_mode`

```cpp
blend_mode
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/renderer/include/atlas/renderer/passes.hpp#L29)

Color composition policy, independent of UI concepts.

<a name="passes_8hpp_1a9f0a8f1609379441d8eb7b677745ace3a94619f8a70068b2591c2eed622525b0e"></a>

#### `opaque`

Replace destination.

<a name="passes_8hpp_1a9f0a8f1609379441d8eb7b677745ace3a425ba845be34129c30efaf16932b54b9"></a>

#### `straight_alpha`

Multiply source RGB by source alpha.

<a name="passes_8hpp_1a9f0a8f1609379441d8eb7b677745ace3a509c056f69a2ee8b5e282c579499828f"></a>

#### `premultiplied_alpha`

Source RGB already includes alpha.

<a name="passes_8hpp_1a4d0855727fd35ef9aa129acd3bed679e"></a>

### `depth_mode`

```cpp
depth_mode
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/renderer/include/atlas/renderer/passes.hpp#L36)

Optional D32 depth testing.

<a name="passes_8hpp_1a4d0855727fd35ef9aa129acd3bed679ea075ae3d2fc31640504f814f60e5ef713"></a>

#### `disabled`

No depth attachment.

<a name="passes_8hpp_1a4d0855727fd35ef9aa129acd3bed679ea06ad287ea83b37a6f9db3d8d10d72c8f"></a>

#### `read_write`

Less-or-equal comparison and depth writes.

<a name="passes_8hpp_1a4d0855727fd35ef9aa129acd3bed679eabefe72871b2de8f4f0e20108517e31fe"></a>

#### `read_only`

Less-or-equal comparison without depth writes.

<a name="passes_8hpp_1a631fcdd9590c685e8441b335a12e4a60"></a>

### `pixel_resource_policy`

```cpp
pixel_resource_policy
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/renderer/include/atlas/renderer/passes.hpp#L44)

Optional exact pixel resource contract for reusable material shader families.

<a name="passes_8hpp_1a631fcdd9590c685e8441b335a12e4a60a00236eacdee8a819e9bf9b3bc7da13c6"></a>

#### `infer`

Preserve the generic shader reflection behavior.

<a name="passes_8hpp_1a631fcdd9590c685e8441b335a12e4a60a49a73c4f0fe16793fd1bb29060180b87"></a>

#### `constants_only`

Require 64 bytes at pixel b1 and forbid t0.

<a name="passes_8hpp_1a631fcdd9590c685e8441b335a12e4a60a871f630b348d965fdb130864f1c27864"></a>

#### `constants_and_texture`

Require 16 bytes at pixel b1 and a texture at t0.

<a name="passes_8hpp_1acb4a3052467d9aee504fa52ff71cd5b8"></a>

### `load_action`

```cpp
load_action
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/renderer/include/atlas/renderer/passes.hpp#L120)

Attachment initialization contract.

<a name="passes_8hpp_1acb4a3052467d9aee504fa52ff71cd5b8a01bc6f8efa4202821e95f4fdf6298b30"></a>

#### `clear`

Initialize the entire attachment.

<a name="passes_8hpp_1acb4a3052467d9aee504fa52ff71cd5b8aec4d1eb36b22d19728e9d1d23ca84d1c"></a>

#### `load`

Require previously initialized stored contents.

<a name="passes_8hpp_1a230ea6e8b06f254285675e5e403c03ae"></a>

### `store_action`

```cpp
store_action
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/renderer/include/atlas/renderer/passes.hpp#L126)

Whether later passes may observe the resulting attachment contents.

<a name="passes_8hpp_1a230ea6e8b06f254285675e5e403c03aea8cd892b7b97ef9489ae4479d3f4ef0fc"></a>

#### `store`

Publish initialized contents.

<a name="passes_8hpp_1a230ea6e8b06f254285675e5e403c03aea70f68bb2f748b85de6526bfe236ea1e9"></a>

#### `discard`

Contents become undefined after this pass.

<a name="passes_8hpp_1a1ab041fa93f6e4858a73f260edfe8603"></a>

### `frame_errc`

```cpp
frame_errc
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/renderer/include/atlas/renderer/passes.hpp#L191)

First failure in ordered CPU validation before command recording.

<a name="passes_8hpp_1a1ab041fa93f6e4858a73f260edfe8603a4f718817b2ba03f2a4fd0498b09b9204"></a>

#### `invalid_handle`

A resource, descriptor or pipeline cannot be resolved.

<a name="passes_8hpp_1a1ab041fa93f6e4858a73f260edfe8603a85893ee89c541dd2a50532bfc7707e0c"></a>

#### `invalid_action`

Unsupported attachment action.

<a name="passes_8hpp_1a1ab041fa93f6e4858a73f260edfe8603af7a2b1f96d1cf0dfb99f47d2d4c2aadd"></a>

#### `uninitialized_load`

Attachment load requires initialized contents.

<a name="passes_8hpp_1a1ab041fa93f6e4858a73f260edfe8603a6a81303b630c0900d0cac31d57192453"></a>

#### `invalid_color`

Clear color must be finite normalized RGBA.

<a name="passes_8hpp_1a1ab041fa93f6e4858a73f260edfe8603af9305eae0d49ac0bb4bc73c5a5cdb0e1"></a>

#### `invalid_constants`

Draw constants must be finite.

<a name="passes_8hpp_1a1ab041fa93f6e4858a73f260edfe8603aeaa4d898d557d598de1f14aacb7e9827"></a>

#### `invalid_scissor`

Scissor exceeds attachment bounds.

<a name="passes_8hpp_1a1ab041fa93f6e4858a73f260edfe8603a44d2b5399adbe52e812b0c110723a19d"></a>

#### `invalid_viewport`

Viewport exceeds attachment bounds.

<a name="passes_8hpp_1a1ab041fa93f6e4858a73f260edfe8603af89e566c158077b6ebd1c97f11ee6dd9"></a>

#### `incompatible_depth`

Pipeline and depth attachment are incompatible.

<a name="passes_8hpp_1a1ab041fa93f6e4858a73f260edfe8603a4d38c1c6eaff0cd015735c391f9e828a"></a>

#### `incompatible_format`

Pipeline color format does not match the attachment.

<a name="passes_8hpp_1a1ab041fa93f6e4858a73f260edfe8603a0191d0d138ac2169f4aa760a55284719"></a>

#### `invalid_vertices`

Draw requires initialized in-bounds triangle vertices.

<a name="passes_8hpp_1a1ab041fa93f6e4858a73f260edfe8603a7923f21a542f9fd57385b0ff4d88b6a7"></a>

#### `invalid_coverage`

Coverage shader requires a linear R8 texture.

<a name="passes_8hpp_1a1ab041fa93f6e4858a73f260edfe8603a3965207478e6a58f7c87af5d49a0c165"></a>

#### `feedback`

Attachment feedback is forbidden.

<a name="passes_8hpp_1a1ab041fa93f6e4858a73f260edfe8603ad2eb27f1d345dc3b7c17f26f3cc90f6e"></a>

#### `uninitialized_texture`

Texture input requires initialized stored contents.

<a name="passes_8hpp_1a1ab041fa93f6e4858a73f260edfe8603a57f8cb47cf0ca665c817f64ebc15f1c2"></a>

#### `unexpected_texture`

Pipeline does not consume a texture binding.

<a name="passes_8hpp_1a1ab041fa93f6e4858a73f260edfe8603a364c6f64555a46f1cd4aa887209a18ca"></a>

#### `pass_limit`

Frame pass limit exceeded.

<a name="passes_8hpp_1a1ab041fa93f6e4858a73f260edfe8603a8c0b7320829636ac9207809ee7616353"></a>

#### `draw_limit`

Frame draw limit exceeded.

<a name="passes_8hpp_1a1ab041fa93f6e4858a73f260edfe8603af43799188fea593cddb08ab61b257419"></a>

#### `invalid_target`

Color attachment requires color_target allocation.

<a name="passes_8hpp_1a1ab041fa93f6e4858a73f260edfe8603a47dd63bde6a10ca70c27965421c631e4"></a>

#### `invalid_depth`

Depth attachment role or extent mismatch.

<a name="passes_8hpp_1a1ab041fa93f6e4858a73f260edfe8603ac6fa38ce34c40eb941b7dae77f556a77"></a>

#### `invalid_clear_depth`

Depth clear must be finite and normalized.

<a name="recording_8hpp_1a28c6b58fd44fa0d383a0c8844f2e6b26"></a>

### `recording_errc`

```cpp
recording_errc
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/renderer/include/atlas/renderer/recording.hpp#L44)

CPU recording outcomes independent of submission and GPU completion.

<a name="recording_8hpp_1a28c6b58fd44fa0d383a0c8844f2e6b26a5ed4e9858ad8d239145ef285b6210a00"></a>

#### `incomplete`

No terminal publication yet.

<a name="recording_8hpp_1a28c6b58fd44fa0d383a0c8844f2e6b26a8188a22e80d543c15b09f9d72113ef8e"></a>

#### `already_started`

Only the first caller may record.

<a name="recording_8hpp_1a28c6b58fd44fa0d383a0c8844f2e6b26a26934eb377001f66e37289a5c93fe284"></a>

#### `failed`

The exclusive recording operation failed.

<a name="renderer_8hpp_1ac4ab611e1a3fad2c1b00f441bbe8ce8d"></a>

### `adapter_preference`

```cpp
adapter_preference
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/renderer/include/atlas/renderer/renderer.hpp#L31)

Device adapter selection policy.

<a name="renderer_8hpp_1ac4ab611e1a3fad2c1b00f441bbe8ce8dac43770d24bae5905214682598c025c5e"></a>

#### `prefer_hardware`

Try hardware adapters first and fall back to WARP if none can create a D3D12 device.

<a name="renderer_8hpp_1ac4ab611e1a3fad2c1b00f441bbe8ce8daf9fa10ba956cacf91d7878861139efb9"></a>

#### `software`

Select the WARP software adapter explicitly.

<a name="renderer_8hpp_1afc11b9776d77fb32f5f10523a3d364be"></a>

### `device_condition`

```cpp
device_condition
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/renderer/include/atlas/renderer/renderer.hpp#L40)

Terminal device-loss classification; automatic in-place recovery is not attempted.

<a name="renderer_8hpp_1afc11b9776d77fb32f5f10523a3d364bea741839f346d6e8126ae38ee76a96fd12"></a>

#### `healthy`

Native device remains usable.

<a name="renderer_8hpp_1afc11b9776d77fb32f5f10523a3d364beab07286ebbb5bc7aa91cc3eaa8bc19711"></a>

#### `removed`

Adapter/device was removed or explicitly invalidated.

<a name="renderer_8hpp_1afc11b9776d77fb32f5f10523a3d364bea86266ee937d97f812a8e57d22b62ee29"></a>

#### `reset`

Driver reset invalidated native resources.

<a name="renderer_8hpp_1afc11b9776d77fb32f5f10523a3d364bea546cb004524c792856b4bbba7192456b"></a>

#### `hung`

GPU command execution failed to make progress.

<a name="renderer_8hpp_1afc11b9776d77fb32f5f10523a3d364bea2ec18e2103bc8615a8d7985008cdd1f5"></a>

#### `driver_error`

Other terminal driver/device failure.

<a name="renderer_8hpp_1a568c2414c5e91457227b8448fd788998"></a>

### `debug_validation`

```cpp
debug_validation
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/renderer/include/atlas/renderer/renderer.hpp#L76)

Optional native validation, with an explicit required mode for development.

<a name="renderer_8hpp_1a568c2414c5e91457227b8448fd788998a075ae3d2fc31640504f814f60e5ef713"></a>

#### `disabled`

Do not request the native debug layer.

<a name="renderer_8hpp_1a568c2414c5e91457227b8448fd788998a0fd18ec5a296844f7532426901001115"></a>

#### `when_available`

Enable native validation when the installed SDK provides it.

<a name="renderer_8hpp_1a568c2414c5e91457227b8448fd788998aac67ede5a84eb5a1add7ff4440e9a485"></a>

#### `required`

Fail initialization if native validation cannot be enabled.

<a name="renderer_8hpp_1adae8844cc521da7149de0b60938475ba"></a>

### `frame_result`

```cpp
frame_result
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/renderer/include/atlas/renderer/renderer.hpp#L121)

Submission outcome; occluded and suspended surfaces should not busy-spin.

<a name="renderer_8hpp_1adae8844cc521da7149de0b60938475baaf57167293fa4002a12c1fe70d87df507"></a>

#### `presented`

A graphics frame was submitted and presented.

<a name="renderer_8hpp_1adae8844cc521da7149de0b60938475baac037b877e3b3c4eb90713d9a1f968a01"></a>

#### `occluded`

Presentation is occluded; the coordinator should wait before trying again.

<a name="renderer_8hpp_1adae8844cc521da7149de0b60938475baa735fda5d72b5c650f3f0435195a211bd"></a>

#### `suspended`

The surface is minimized or has a zero extent; no commands were submitted.

<a name="renderer_8hpp_1adae8844cc521da7149de0b60938475baaaf8de8c537e4a2d3ada1a2f98a39ab79"></a>

#### `surface_closed`

The native owner requested close; no commands were submitted.

<a name="resources_8hpp_1aced1d9b69dfe7e6376b69251c82c385d"></a>

### `resource_state`

```cpp
resource_state
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/renderer/include/atlas/renderer/resources.hpp#L49)

Explicit scheduled resource state on the single queue.

<a name="resources_8hpp_1aced1d9b69dfe7e6376b69251c82c385dae0dbfabccb952c9243c2bb07647f5138"></a>

#### `copy_destination`

Resource is scheduled as an upload destination.

<a name="resources_8hpp_1aced1d9b69dfe7e6376b69251c82c385da64c3698f9ea067735b23a1c7a405437e"></a>

#### `shader_read`

Resource is scheduled for generic buffer or texture shader reads.

<a name="resources_8hpp_1aced1d9b69dfe7e6376b69251c82c385da751fdad2b83af8ed443d3c2d6efd7822"></a>

#### `copy_source`

Resource is scheduled as a copy source.

<a name="resources_8hpp_1aced1d9b69dfe7e6376b69251c82c385dad45c5bd809b1fc46e5f3a29c44acde8d"></a>

#### `render_target`

Color attachment write state.

<a name="resources_8hpp_1aced1d9b69dfe7e6376b69251c82c385dafa43aa3ae13bbe7fe687f24ced7cc7c3"></a>

#### `depth_write`

Depth attachment read/write state.

<a name="resources_8hpp_1a79b65ea4b3d057f7c1d781e6b04e138d"></a>

### `texture_role`

```cpp
texture_role
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/renderer/include/atlas/renderer/resources.hpp#L62)

Texture allocation capabilities fixed at creation.

<a name="resources_8hpp_1a79b65ea4b3d057f7c1d781e6b04e138da1e44d801f1e021c1d11bab71e06e86dd"></a>

#### `sampled`

RGBA8 shader input.

<a name="resources_8hpp_1a79b65ea4b3d057f7c1d781e6b04e138da3fcb56066961279763d926135b8436dd"></a>

#### `color_target`

RGBA8 render output, also sampleable.

<a name="resources_8hpp_1a79b65ea4b3d057f7c1d781e6b04e138dac8959aee3890bfe82a5a89e6bc7af455"></a>

#### `depth_target`

D32 depth output, not sampleable.

<a name="resources_8hpp_1a1ed42da6188dac77a45592afd2d074b2"></a>

### `texture_format`

```cpp
texture_format
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/renderer/include/atlas/renderer/resources.hpp#L77)

Texel storage and transfer function used by shader views and attachments.

<a name="resources_8hpp_1a1ed42da6188dac77a45592afd2d074b2a2bd9c0ed00116be1258e0cc66617d7c8"></a>

#### `automatic`

RGBA8 UNORM for color and D32 float for depth.

<a name="resources_8hpp_1a1ed42da6188dac77a45592afd2d074b2a9c30a57b56cc2f3d801bdba7abba4407"></a>

#### `rgba8_unorm`

Linear RGBA8.

<a name="resources_8hpp_1a1ed42da6188dac77a45592afd2d074b2a3dd904799967ec12457c7ed364a7a743"></a>

#### `rgba8_srgb`

sRGB RGB channels, linear alpha.

<a name="resources_8hpp_1a1ed42da6188dac77a45592afd2d074b2a18cb52b2cae3cdc3c65dea6ee91f0944"></a>

#### `r8_unorm`

Linear red channel, suitable for coverage atlases.

<a name="resources_8hpp_1a1ed42da6188dac77a45592afd2d074b2a38d2b88c24a2a4da1a214b095a56dbf1"></a>

#### `d32_float`

IEEE float depth.

<a name="resources_8hpp_1a2ce3d9ad6b2453005ac60064485314d2"></a>

### `collection_errc`

```cpp
collection_errc
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/renderer/include/atlas/renderer/resources.hpp#L131)

A nonblocking collection request cannot advance past an unobserved fence.

<a name="resources_8hpp_1a2ce3d9ad6b2453005ac60064485314d2af948e0eb747dbc4bb16dbcb2f2a5fae0"></a>

#### `invalid_token`

Foreign, malformed or unissued point.

<a name="resources_8hpp_1a2ce3d9ad6b2453005ac60064485314d2a7c6c2e5d48ab37a007cbf70d3ea25fa4"></a>

#### `pending`

The GPU has not completed this point.

## Typedef

<a name="passes_8hpp_1a9048cb0e2db7390195dface405758cb3"></a>

### `pipeline_handle`

```cpp
using atlas::renderer::pipeline_handle = resource_handle<pipeline_tag>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/renderer/include/atlas/renderer/passes.hpp#L84)

Renderer-local generation and provenance.

<a name="passes_8hpp_1a624c64c09f76709ab701a8eb5c9bfb81"></a>

### `frame_validation_result`

```cpp
using atlas::renderer::frame_validation_result = result<void, frame_errc>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/renderer/include/atlas/renderer/passes.hpp#L213)

CPU validation only.

<a name="recording_8hpp_1a9f449c897eabb0be8f238e43a818537d"></a>

### `recording_result`

```cpp
using atlas::renderer::recording_result = result<void, recording_errc>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/renderer/include/atlas/renderer/recording.hpp#L50)

One CPU task outcome.

<a name="resources_8hpp_1aa231f722ac695d4c2fb80425fc02ac0b"></a>

### `buffer_handle`

```cpp
using atlas::renderer::buffer_handle = resource_handle<buffer_tag>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/renderer/include/atlas/renderer/resources.hpp#L31)

Typed GPU buffer identity.

<a name="resources_8hpp_1a633d2c406cd33426f2d25fe6192c0880"></a>

### `texture_handle`

```cpp
using atlas::renderer::texture_handle = resource_handle<texture_tag>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/renderer/include/atlas/renderer/resources.hpp#L32)

Typed 2D texture identity.

<a name="resources_8hpp_1a36cb65c397baebce3a9e7532e066f46e"></a>

### `descriptor_handle`

```cpp
using atlas::renderer::descriptor_handle = resource_handle<descriptor_tag>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/renderer/include/atlas/renderer/resources.hpp#L33)

Typed texture SRV identity.

<a name="resources_8hpp_1a21e1734920403d522dd4a9102727be45"></a>

### `collection_result`

```cpp
using atlas::renderer::collection_result = result<void, collection_errc>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/renderer/include/atlas/renderer/resources.hpp#L136)

Completion-gated reclamation.

## Func

<a name="passes_8hpp_1a0806b3cb6fe015f2cf4e45051a17ecf9"></a>

### `reflect_pixel_constants`

```cpp
std::vector< pixel_constant > atlas::renderer::reflect_pixel_constants(const pipeline_description &description)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/renderer/include/atlas/renderer/passes.hpp#L80)

Compile and reflect a custom pixel entry without a device or source file access.

<a name="renderer_8hpp_1a0573ccea567146c5edb6f88c77b6aa85"></a>

### `backend_available`

```cpp
bool atlas::renderer::backend_available() noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/renderer/include/atlas/renderer/renderer.hpp#L148)

Whether the native graphics backend was compiled.

