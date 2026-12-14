# atlas::renderer::pipeline_description

[Library index](library-renderer)

[Source](https://github.com/ocarizr/atlas-ui/blob/192db3dadfc62b69563d10d524f121241f141b8d/libs/renderer/include/atlas/renderer/passes.hpp#L51)

Immutable pipeline creation input; no shader file access is performed.

## Public Attrib

<a name="structatlas_1_1renderer_1_1pipeline__description_1a3fbfe7af3651ad85f3ed7343b3525f27"></a>

### `program`

```cpp
shader_program atlas::renderer::pipeline_description::program = shader_program::colored
```

[Source](https://github.com/ocarizr/atlas-ui/blob/192db3dadfc62b69563d10d524f121241f141b8d/libs/renderer/include/atlas/renderer/passes.hpp#L53)

Builtin default.

<a name="structatlas_1_1renderer_1_1pipeline__description_1ae33f0e3f520195f9c4cbc10b3d1b9640"></a>

### `blend`

```cpp
blend_mode atlas::renderer::pipeline_description::blend = blend_mode::opaque
```

[Source](https://github.com/ocarizr/atlas-ui/blob/192db3dadfc62b69563d10d524f121241f141b8d/libs/renderer/include/atlas/renderer/passes.hpp#L54)

Color blend equation.

<a name="structatlas_1_1renderer_1_1pipeline__description_1a588171d2581a7ce76459ea9696273782"></a>

### `depth`

```cpp
depth_mode atlas::renderer::pipeline_description::depth = depth_mode::disabled
```

[Source](https://github.com/ocarizr/atlas-ui/blob/192db3dadfc62b69563d10d524f121241f141b8d/libs/renderer/include/atlas/renderer/passes.hpp#L55)

Depth attachment compatibility.

<a name="structatlas_1_1renderer_1_1pipeline__description_1a6730bb9aee2cc03720dedcc1d9a6edd5"></a>

### `linear_sampling`

```cpp
bool atlas::renderer::pipeline_description::linear_sampling = true
```

[Source](https://github.com/ocarizr/atlas-ui/blob/192db3dadfc62b69563d10d524f121241f141b8d/libs/renderer/include/atlas/renderer/passes.hpp#L56)

Clamp sampler uses linear or nearest filtering.

<a name="structatlas_1_1renderer_1_1pipeline__description_1a4927cd72fef40334bc039bb3e134b603"></a>

### `source`

```cpp
std::string atlas::renderer::pipeline_description::source
```

[Source](https://github.com/ocarizr/atlas-ui/blob/192db3dadfc62b69563d10d524f121241f141b8d/libs/renderer/include/atlas/renderer/passes.hpp#L57)

Custom shader source, bounded to 1 MiB.

<a name="structatlas_1_1renderer_1_1pipeline__description_1a73358d5f4e76e23c4cd571acfe12a656"></a>

### `vertex_entry`

```cpp
std::string atlas::renderer::pipeline_description::vertex_entry = "vertex_main"
```

[Source](https://github.com/ocarizr/atlas-ui/blob/192db3dadfc62b69563d10d524f121241f141b8d/libs/renderer/include/atlas/renderer/passes.hpp#L58)

Custom vertex entry identifier.

<a name="structatlas_1_1renderer_1_1pipeline__description_1af90cd1c6b277f44308321aad61b7183f"></a>

### `pixel_entry`

```cpp
std::string atlas::renderer::pipeline_description::pixel_entry = "pixel_main"
```

[Source](https://github.com/ocarizr/atlas-ui/blob/192db3dadfc62b69563d10d524f121241f141b8d/libs/renderer/include/atlas/renderer/passes.hpp#L59)

Custom pixel entry identifier.

<a name="structatlas_1_1renderer_1_1pipeline__description_1a65182b0d9f0b754859f4f100aa8bbe91"></a>

### `pixel_parameters`

```cpp
bool atlas::renderer::pipeline_description::pixel_parameters = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/192db3dadfc62b69563d10d524f121241f141b8d/libs/renderer/include/atlas/renderer/passes.hpp#L60)

Opt in to sixteen float constants at pixel b1.

<a name="structatlas_1_1renderer_1_1pipeline__description_1ac27f26620b33f0ee1fc9563505017629"></a>

### `color_format`

```cpp
texture_format atlas::renderer::pipeline_description::color_format = texture_format::rgba8_unorm
```

[Source](https://github.com/ocarizr/atlas-ui/blob/192db3dadfc62b69563d10d524f121241f141b8d/libs/renderer/include/atlas/renderer/passes.hpp#L61)

Required attachment format.

<a name="structatlas_1_1renderer_1_1pipeline__description_1af908667caf52984b797e396d2d35847f"></a>

### `pixel_resources`

```cpp
pixel_resource_policy atlas::renderer::pipeline_description::pixel_resources = pixel_resource_policy::infer
```

[Source](https://github.com/ocarizr/atlas-ui/blob/192db3dadfc62b69563d10d524f121241f141b8d/libs/renderer/include/atlas/renderer/passes.hpp#L62)

Reflection policy.

<a name="structatlas_1_1renderer_1_1pipeline__description_1a30ce6346ae94711452d6763a1c33df52"></a>

### `builtin_vertex`

```cpp
bool atlas::renderer::pipeline_description::builtin_vertex = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/192db3dadfc62b69563d10d524f121241f141b8d/libs/renderer/include/atlas/renderer/passes.hpp#L63)

Use the fixed vertex shader with a custom pixel program.

## Public Func

<a name="structatlas_1_1renderer_1_1pipeline__description_1afb7fb730eb3692cf6a5dc8af0cd971cf"></a>

### `validate`

```cpp
void atlas::renderer::pipeline_description::validate() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/192db3dadfc62b69563d10d524f121241f141b8d/libs/renderer/include/atlas/renderer/passes.hpp#L64)

Reject unsupported enums and malformed shader inputs.

<a name="structatlas_1_1renderer_1_1pipeline__description_1a6f53c499321c953c98c3892bf6c43818"></a>

### `operator==`

```cpp
bool atlas::renderer::pipeline_description::operator==(const pipeline_description &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/192db3dadfc62b69563d10d524f121241f141b8d/libs/renderer/include/atlas/renderer/passes.hpp#L65)

Compare all cache inputs.

