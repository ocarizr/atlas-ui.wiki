# atlas::renderer_content::texture_upload

[Library index](library-renderer_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/renderer_content/include/atlas/renderer_content/gpu_content.hpp#L19)

Coordinator-only ownership; resource_store must outlive this object.

## Public Func

<a name="classatlas_1_1renderer__content_1_1texture__upload_1a8d14d9da715de95d31efc16c30c8c888"></a>

### `texture_upload`

```cpp
atlas::renderer_content::texture_upload::texture_upload(renderer::resource_store &resources, std::shared_ptr< const image_data > image, diagnostics::services destinations={}, renderer::texture_format format=renderer::texture_format::rgba8_unorm)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/renderer_content/include/atlas/renderer_content/gpu_content.hpp#L23)

Snapshot decoded pixels with explicit encoding and rollback on failure.

<a name="classatlas_1_1renderer__content_1_1texture__upload_1a8b761f0e9e486213b9d79c2f634e8c4f"></a>

### `~texture_upload`

```cpp
atlas::renderer_content::texture_upload::~texture_upload()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/renderer_content/include/atlas/renderer_content/gpu_content.hpp#L26)

Retire native resources through their last GPU fence without waiting.

<a name="classatlas_1_1renderer__content_1_1texture__upload_1a1e34ecf0f134fdae7f4b578ccc83c0f6"></a>

### `texture_upload`

```cpp
atlas::renderer_content::texture_upload::texture_upload(const texture_upload &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/renderer_content/include/atlas/renderer_content/gpu_content.hpp#L27)

One owner retires the binding.

<a name="classatlas_1_1renderer__content_1_1texture__upload_1a500604787bbaef060c0c878570bb6e43"></a>

### `operator=`

```cpp
texture_upload & atlas::renderer_content::texture_upload::operator=(const texture_upload &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/renderer_content/include/atlas/renderer_content/gpu_content.hpp#L28)

Resource identities are unique.

<a name="classatlas_1_1renderer__content_1_1texture__upload_1a93933489efadf2ee9df98c21380d6b50"></a>

### `ready`

```cpp
bool atlas::renderer_content::texture_upload::ready()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/renderer_content/include/atlas/renderer_content/gpu_content.hpp#L29)

Poll upload completion and release decoded pixels when the fence completes.

<a name="classatlas_1_1renderer__content_1_1texture__upload_1a505128cf8b46073b5996b947d0d48424"></a>

### `binding`

```cpp
texture_binding atlas::renderer_content::texture_upload::binding()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/renderer_content/include/atlas/renderer_content/gpu_content.hpp#L30)

Reject use before GPU initialization or after cancellation.

<a name="classatlas_1_1renderer__content_1_1texture__upload_1aee11605d118c056642f94a17394639e7"></a>

### `cancel`

```cpp
void atlas::renderer_content::texture_upload::cancel()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/renderer_content/include/atlas/renderer_content/gpu_content.hpp#L31)

Invalidate handles and retire staging/resources safely after submission.

