# atlas::renderer

[Library index](library-renderer)

[Source](https://github.com/ocarizr/atlas-ui/blob/cc6be3677d19ca86814b05cf182e2fc0c32450f8/libs/renderer/include/atlas/renderer/passes.hpp#L11)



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

[Source](https://github.com/ocarizr/atlas-ui/blob/cc6be3677d19ca86814b05cf182e2fc0c32450f8/libs/renderer/include/atlas/renderer/passes.hpp#L21)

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

[Source](https://github.com/ocarizr/atlas-ui/blob/cc6be3677d19ca86814b05cf182e2fc0c32450f8/libs/renderer/include/atlas/renderer/passes.hpp#L29)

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

[Source](https://github.com/ocarizr/atlas-ui/blob/cc6be3677d19ca86814b05cf182e2fc0c32450f8/libs/renderer/include/atlas/renderer/passes.hpp#L36)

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

[Source](https://github.com/ocarizr/atlas-ui/blob/cc6be3677d19ca86814b05cf182e2fc0c32450f8/libs/renderer/include/atlas/renderer/passes.hpp#L44)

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

[Source](https://github.com/ocarizr/atlas-ui/blob/cc6be3677d19ca86814b05cf182e2fc0c32450f8/libs/renderer/include/atlas/renderer/passes.hpp#L120)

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

[Source](https://github.com/ocarizr/atlas-ui/blob/cc6be3677d19ca86814b05cf182e2fc0c32450f8/libs/renderer/include/atlas/renderer/passes.hpp#L126)

Whether later passes may observe the resulting attachment contents.

<a name="passes_8hpp_1a230ea6e8b06f254285675e5e403c03aea8cd892b7b97ef9489ae4479d3f4ef0fc"></a>

#### `store`

Publish initialized contents.

<a name="passes_8hpp_1a230ea6e8b06f254285675e5e403c03aea70f68bb2f748b85de6526bfe236ea1e9"></a>

#### `discard`

Contents become undefined after this pass.

<a name="renderer_8hpp_1ac4ab611e1a3fad2c1b00f441bbe8ce8d"></a>

### `adapter_preference`

```cpp
adapter_preference
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cc6be3677d19ca86814b05cf182e2fc0c32450f8/libs/renderer/include/atlas/renderer/renderer.hpp#L31)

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

[Source](https://github.com/ocarizr/atlas-ui/blob/cc6be3677d19ca86814b05cf182e2fc0c32450f8/libs/renderer/include/atlas/renderer/renderer.hpp#L40)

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

[Source](https://github.com/ocarizr/atlas-ui/blob/cc6be3677d19ca86814b05cf182e2fc0c32450f8/libs/renderer/include/atlas/renderer/renderer.hpp#L76)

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

[Source](https://github.com/ocarizr/atlas-ui/blob/cc6be3677d19ca86814b05cf182e2fc0c32450f8/libs/renderer/include/atlas/renderer/renderer.hpp#L121)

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

[Source](https://github.com/ocarizr/atlas-ui/blob/cc6be3677d19ca86814b05cf182e2fc0c32450f8/libs/renderer/include/atlas/renderer/resources.hpp#L48)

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

[Source](https://github.com/ocarizr/atlas-ui/blob/cc6be3677d19ca86814b05cf182e2fc0c32450f8/libs/renderer/include/atlas/renderer/resources.hpp#L61)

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

[Source](https://github.com/ocarizr/atlas-ui/blob/cc6be3677d19ca86814b05cf182e2fc0c32450f8/libs/renderer/include/atlas/renderer/resources.hpp#L76)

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

## Typedef

<a name="passes_8hpp_1a9048cb0e2db7390195dface405758cb3"></a>

### `pipeline_handle`

```cpp
using atlas::renderer::pipeline_handle = resource_handle<pipeline_tag>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cc6be3677d19ca86814b05cf182e2fc0c32450f8/libs/renderer/include/atlas/renderer/passes.hpp#L84)

Renderer-local generation and provenance.

<a name="resources_8hpp_1aa231f722ac695d4c2fb80425fc02ac0b"></a>

### `buffer_handle`

```cpp
using atlas::renderer::buffer_handle = resource_handle<buffer_tag>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cc6be3677d19ca86814b05cf182e2fc0c32450f8/libs/renderer/include/atlas/renderer/resources.hpp#L30)

Typed GPU buffer identity.

<a name="resources_8hpp_1a633d2c406cd33426f2d25fe6192c0880"></a>

### `texture_handle`

```cpp
using atlas::renderer::texture_handle = resource_handle<texture_tag>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cc6be3677d19ca86814b05cf182e2fc0c32450f8/libs/renderer/include/atlas/renderer/resources.hpp#L31)

Typed 2D texture identity.

<a name="resources_8hpp_1a36cb65c397baebce3a9e7532e066f46e"></a>

### `descriptor_handle`

```cpp
using atlas::renderer::descriptor_handle = resource_handle<descriptor_tag>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cc6be3677d19ca86814b05cf182e2fc0c32450f8/libs/renderer/include/atlas/renderer/resources.hpp#L32)

Typed texture SRV identity.

## Func

<a name="passes_8hpp_1a0806b3cb6fe015f2cf4e45051a17ecf9"></a>

### `reflect_pixel_constants`

```cpp
std::vector< pixel_constant > atlas::renderer::reflect_pixel_constants(const pipeline_description &description)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cc6be3677d19ca86814b05cf182e2fc0c32450f8/libs/renderer/include/atlas/renderer/passes.hpp#L80)

Compile and reflect a custom pixel entry without a device or source file access.

<a name="renderer_8hpp_1a0573ccea567146c5edb6f88c77b6aa85"></a>

### `backend_available`

```cpp
bool atlas::renderer::backend_available() noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cc6be3677d19ca86814b05cf182e2fc0c32450f8/libs/renderer/include/atlas/renderer/renderer.hpp#L148)

Whether the native graphics backend was compiled.

