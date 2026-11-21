# atlas::renderer_content::texture_binding

[Library index](library-renderer_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/b661158bfe7bf61b47b2c0bb216a7e8f5484227f/libs/renderer_content/include/atlas/renderer_content/gpu_content.hpp#L12)

Uploaded sampled texture and its retained descriptor; owned by [texture_upload](api-renderer_content-classatlas_1_1renderer__content_1_1texture__upload).

## Public Attrib

<a name="structatlas_1_1renderer__content_1_1texture__binding_1aa94ce05a88afe555e20feadde4e95ab8"></a>

### `texture`

```cpp
renderer::texture_handle atlas::renderer_content::texture_binding::texture
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b661158bfe7bf61b47b2c0bb216a7e8f5484227f/libs/renderer_content/include/atlas/renderer_content/gpu_content.hpp#L14)

Valid until its upload owner is destroyed/cancelled.

<a name="structatlas_1_1renderer__content_1_1texture__binding_1a193094f4446bc3aed3dc1fd70ebcbdb4"></a>

### `view`

```cpp
renderer::descriptor_handle atlas::renderer_content::texture_binding::view
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b661158bfe7bf61b47b2c0bb216a7e8f5484227f/libs/renderer_content/include/atlas/renderer_content/gpu_content.hpp#L15)

Shader-readable RGBA8 view.

