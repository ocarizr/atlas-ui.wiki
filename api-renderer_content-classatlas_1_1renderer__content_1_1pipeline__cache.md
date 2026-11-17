# atlas::renderer_content::pipeline_cache

[Library index](library-renderer_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/0329606b84469bc63b7e1580f8d3f272e27ab5ea/libs/renderer_content/include/atlas/renderer_content/gpu_content.hpp#L41)

Bounded process-local cache; pass_renderer must outlive it, all calls on its coordinator.

- [atlas::renderer_content::pipeline_cache::entry](api-renderer_content-structatlas_1_1renderer__content_1_1pipeline__cache_1_1entry)

## Public Func

<a name="classatlas_1_1renderer__content_1_1pipeline__cache_1a6866537797fe677916be11614974effd"></a>

### `pipeline_cache`

```cpp
atlas::renderer_content::pipeline_cache::pipeline_cache(renderer::pass_renderer &renderer, std::size_t capacity=32, diagnostics::services destinations={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0329606b84469bc63b7e1580f8d3f272e27ab5ea/libs/renderer_content/include/atlas/renderer_content/gpu_content.hpp#L44)

Bound exact-key reuse within one renderer/device lifetime.

<a name="classatlas_1_1renderer__content_1_1pipeline__cache_1a0a7e7b7e02651d2a31151cd3963b9278"></a>

### `~pipeline_cache`

```cpp
atlas::renderer_content::pipeline_cache::~pipeline_cache()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0329606b84469bc63b7e1580f8d3f272e27ab5ea/libs/renderer_content/include/atlas/renderer_content/gpu_content.hpp#L47)

Retire all cached pipelines using renderer fence protection.

<a name="classatlas_1_1renderer__content_1_1pipeline__cache_1a7ffdaf7576d7078e19d2cb1e81d75c45"></a>

### `pipeline_cache`

```cpp
atlas::renderer_content::pipeline_cache::pipeline_cache(const pipeline_cache &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0329606b84469bc63b7e1580f8d3f272e27ab5ea/libs/renderer_content/include/atlas/renderer_content/gpu_content.hpp#L48)

Cached handles have one retirement owner.

<a name="classatlas_1_1renderer__content_1_1pipeline__cache_1a702b61ddc940df51029562eaf0c26b1c"></a>

### `operator=`

```cpp
pipeline_cache & atlas::renderer_content::pipeline_cache::operator=(const pipeline_cache &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0329606b84469bc63b7e1580f8d3f272e27ab5ea/libs/renderer_content/include/atlas/renderer_content/gpu_content.hpp#L49)

Preserve unique cache ownership.

<a name="classatlas_1_1renderer__content_1_1pipeline__cache_1a5f02239665be66c1c8bcae7c848e1590"></a>

### `get`

```cpp
renderer::pipeline_handle atlas::renderer_content::pipeline_cache::get(const renderer::pipeline_description &description)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0329606b84469bc63b7e1580f8d3f272e27ab5ea/libs/renderer_content/include/atlas/renderer_content/gpu_content.hpp#L50)

Compile once for exact source/entry/state, never cache failed construction.

<a name="classatlas_1_1renderer__content_1_1pipeline__cache_1a0681105c7279cf4a2a0c35397216f0c6"></a>

### `clear`

```cpp
void atlas::renderer_content::pipeline_cache::clear()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0329606b84469bc63b7e1580f8d3f272e27ab5ea/libs/renderer_content/include/atlas/renderer_content/gpu_content.hpp#L53)

Invalidate cached handles; native objects retire after their last GPU use.

<a name="classatlas_1_1renderer__content_1_1pipeline__cache_1ae3ff6a663a5d6c616426a7078a3efaf2"></a>

### `size`

```cpp
std::size_t atlas::renderer_content::pipeline_cache::size() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0329606b84469bc63b7e1580f8d3f272e27ab5ea/libs/renderer_content/include/atlas/renderer_content/gpu_content.hpp#L55)

Number of successful unique descriptions retained; coordinator-only.

