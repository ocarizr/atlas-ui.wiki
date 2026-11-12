# atlas::renderer::pipeline_description

[Library index](library-renderer)

[Source](https://github.com/ocarizr/atlas-ui/blob/122daf2893822ef647d503b7cd788f3e9399b112/libs/renderer/include/atlas/renderer/passes.hpp#L42)

Immutable pipeline creation input; no shader file access is performed.

## Public Attrib

<a name="structatlas_1_1renderer_1_1pipeline__description_1a3fbfe7af3651ad85f3ed7343b3525f27"></a>

### `program`

```cpp
shader_program atlas::renderer::pipeline_description::program = shader_program::colored
```

[Source](https://github.com/ocarizr/atlas-ui/blob/122daf2893822ef647d503b7cd788f3e9399b112/libs/renderer/include/atlas/renderer/passes.hpp#L44)

Builtin default.

<a name="structatlas_1_1renderer_1_1pipeline__description_1ae33f0e3f520195f9c4cbc10b3d1b9640"></a>

### `blend`

```cpp
blend_mode atlas::renderer::pipeline_description::blend = blend_mode::opaque
```

[Source](https://github.com/ocarizr/atlas-ui/blob/122daf2893822ef647d503b7cd788f3e9399b112/libs/renderer/include/atlas/renderer/passes.hpp#L45)

Color blend equation.

<a name="structatlas_1_1renderer_1_1pipeline__description_1a588171d2581a7ce76459ea9696273782"></a>

### `depth`

```cpp
depth_mode atlas::renderer::pipeline_description::depth = depth_mode::disabled
```

[Source](https://github.com/ocarizr/atlas-ui/blob/122daf2893822ef647d503b7cd788f3e9399b112/libs/renderer/include/atlas/renderer/passes.hpp#L46)

Depth attachment compatibility.

<a name="structatlas_1_1renderer_1_1pipeline__description_1a6730bb9aee2cc03720dedcc1d9a6edd5"></a>

### `linear_sampling`

```cpp
bool atlas::renderer::pipeline_description::linear_sampling = true
```

[Source](https://github.com/ocarizr/atlas-ui/blob/122daf2893822ef647d503b7cd788f3e9399b112/libs/renderer/include/atlas/renderer/passes.hpp#L47)

Clamp sampler uses linear or nearest filtering.

<a name="structatlas_1_1renderer_1_1pipeline__description_1a4927cd72fef40334bc039bb3e134b603"></a>

### `source`

```cpp
std::string atlas::renderer::pipeline_description::source
```

[Source](https://github.com/ocarizr/atlas-ui/blob/122daf2893822ef647d503b7cd788f3e9399b112/libs/renderer/include/atlas/renderer/passes.hpp#L48)

Custom shader source, bounded to 1 MiB.

<a name="structatlas_1_1renderer_1_1pipeline__description_1a73358d5f4e76e23c4cd571acfe12a656"></a>

### `vertex_entry`

```cpp
std::string atlas::renderer::pipeline_description::vertex_entry = "vertex_main"
```

[Source](https://github.com/ocarizr/atlas-ui/blob/122daf2893822ef647d503b7cd788f3e9399b112/libs/renderer/include/atlas/renderer/passes.hpp#L49)

Custom vertex entry identifier.

<a name="structatlas_1_1renderer_1_1pipeline__description_1af90cd1c6b277f44308321aad61b7183f"></a>

### `pixel_entry`

```cpp
std::string atlas::renderer::pipeline_description::pixel_entry = "pixel_main"
```

[Source](https://github.com/ocarizr/atlas-ui/blob/122daf2893822ef647d503b7cd788f3e9399b112/libs/renderer/include/atlas/renderer/passes.hpp#L50)

Custom pixel entry identifier.

## Public Func

<a name="structatlas_1_1renderer_1_1pipeline__description_1afb7fb730eb3692cf6a5dc8af0cd971cf"></a>

### `validate`

```cpp
void atlas::renderer::pipeline_description::validate() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/122daf2893822ef647d503b7cd788f3e9399b112/libs/renderer/include/atlas/renderer/passes.hpp#L51)

Reject unsupported enums and malformed shader inputs.

