# atlas::renderer::draw_packet

[Library index](library-renderer)

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/renderer/include/atlas/renderer/passes.hpp#L105)

Value-only triangle-list command; handles resolve only on the coordinator.

## Public Attrib

<a name="structatlas_1_1renderer_1_1draw__packet_1a57dae27a1874e7c25d4665df52ce68f1"></a>

### `pipeline`

```cpp
pipeline_handle atlas::renderer::draw_packet::pipeline
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/renderer/include/atlas/renderer/passes.hpp#L107)

Pipeline owner and generation.

<a name="structatlas_1_1renderer_1_1draw__packet_1ab10f3c3df60d1955850353e9b258cd8b"></a>

### `vertices`

```cpp
buffer_handle atlas::renderer::draw_packet::vertices
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/renderer/include/atlas/renderer/passes.hpp#L108)

Fully initialized interleaved vertex buffer.

<a name="structatlas_1_1renderer_1_1draw__packet_1a2073af9d3d7f1295e4a1f5696a6b91a2"></a>

### `texture`

```cpp
descriptor_handle atlas::renderer::draw_packet::texture
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/renderer/include/atlas/renderer/passes.hpp#L109)

Required only when the shader reads t0.

<a name="structatlas_1_1renderer_1_1draw__packet_1a21aee4f583b0c3dc750c98bc7ccbfd88"></a>

### `first_vertex`

```cpp
std::uint32_t atlas::renderer::draw_packet::first_vertex = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/renderer/include/atlas/renderer/passes.hpp#L110)

Starting vertex in the buffer.

<a name="structatlas_1_1renderer_1_1draw__packet_1a3daf0752a906374088583a5714e1f201"></a>

### `vertex_count`

```cpp
std::uint32_t atlas::renderer::draw_packet::vertex_count = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/renderer/include/atlas/renderer/passes.hpp#L111)

Positive multiple of three.

<a name="structatlas_1_1renderer_1_1draw__packet_1ab83f7906599a5c468b6eef4f61c0c725"></a>

### `transform`

```cpp
std::array<float, 16> atlas::renderer::draw_packet::transform {1, 0, 0, 0, 0, 1, 0, 0,
                                    0, 0, 1, 0, 0, 0, 0, 1}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/renderer/include/atlas/renderer/passes.hpp#L112)

Row-major b0 matrix.

<a name="structatlas_1_1renderer_1_1draw__packet_1a9da66dc431bd503cdb2586313d61e0cd"></a>

### `tint`

```cpp
std::array<float, 4> atlas::renderer::draw_packet::tint {1, 1, 1, 1}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/renderer/include/atlas/renderer/passes.hpp#L114)

b0 color multiplier.

<a name="structatlas_1_1renderer_1_1draw__packet_1a72a4ab8d91806066378ca00458a7f929"></a>

### `scissor`

```cpp
std::optional<pixel_rectangle> atlas::renderer::draw_packet::scissor
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/renderer/include/atlas/renderer/passes.hpp#L115)

Defaults to the full attachment.

<a name="structatlas_1_1renderer_1_1draw__packet_1a01c49f16d7de8ae0b1ee8861371b0977"></a>

### `viewport`

```cpp
std::optional<pixel_viewport> atlas::renderer::draw_packet::viewport
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/renderer/include/atlas/renderer/passes.hpp#L116)

Defaults to the full attachment.

<a name="structatlas_1_1renderer_1_1draw__packet_1a0f932a75d19f8f07ac8d4e7b9a1f3a87"></a>

### `pixel_parameters`

```cpp
std::array<float, 16> atlas::renderer::draw_packet::pixel_parameters {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/renderer/include/atlas/renderer/passes.hpp#L117)

Optional custom shader b1 payload.

