# atlas::renderer

[Library index](library-renderer)

[Source](https://github.com/ocarizr/atlas-ui/blob/c557c09e4fdf210e19037e9b95061c7649c3242a/libs/renderer/include/atlas/renderer/renderer.hpp#L21)



- [atlas::renderer::device_options](api-renderer-structatlas_1_1renderer_1_1device__options)

- [atlas::renderer::surface_options](api-renderer-structatlas_1_1renderer_1_1surface__options)

- [atlas::renderer::surface_extent](api-renderer-structatlas_1_1renderer_1_1surface__extent)

- [atlas::renderer::frame_description](api-renderer-structatlas_1_1renderer_1_1frame__description)

- [atlas::renderer::frame_image](api-renderer-structatlas_1_1renderer_1_1frame__image)

- [atlas::renderer::device_info](api-renderer-structatlas_1_1renderer_1_1device__info)

- [atlas::renderer::device](api-renderer-classatlas_1_1renderer_1_1device)

- [atlas::renderer::presentation_surface](api-renderer-classatlas_1_1renderer_1_1presentation__surface)

## Enum

<a name="renderer_8hpp_1ac4ab611e1a3fad2c1b00f441bbe8ce8d"></a>

### `adapter_preference`

```cpp
adapter_preference
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c557c09e4fdf210e19037e9b95061c7649c3242a/libs/renderer/include/atlas/renderer/renderer.hpp#L24)

Device adapter selection policy.

<a name="renderer_8hpp_1ac4ab611e1a3fad2c1b00f441bbe8ce8dac43770d24bae5905214682598c025c5e"></a>

#### `prefer_hardware`

Try hardware adapters first and fall back to WARP if none can create a D3D12 device.

<a name="renderer_8hpp_1ac4ab611e1a3fad2c1b00f441bbe8ce8daf9fa10ba956cacf91d7878861139efb9"></a>

#### `software`

Select the WARP software adapter explicitly.

<a name="renderer_8hpp_1a568c2414c5e91457227b8448fd788998"></a>

### `debug_validation`

```cpp
debug_validation
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c557c09e4fdf210e19037e9b95061c7649c3242a/libs/renderer/include/atlas/renderer/renderer.hpp#L32)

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

[Source](https://github.com/ocarizr/atlas-ui/blob/c557c09e4fdf210e19037e9b95061c7649c3242a/libs/renderer/include/atlas/renderer/renderer.hpp#L77)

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

## Func

<a name="renderer_8hpp_1a0573ccea567146c5edb6f88c77b6aa85"></a>

### `backend_available`

```cpp
bool atlas::renderer::backend_available() noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c557c09e4fdf210e19037e9b95061c7649c3242a/libs/renderer/include/atlas/renderer/renderer.hpp#L104)

Whether the native graphics backend was compiled.

