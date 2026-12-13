# atlas::renderer_content::pipeline_cache::entry

[Library index](library-renderer_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/renderer_content/include/atlas/renderer_content/gpu_content.hpp#L58)

One exact pipeline key and its renderer-owned native identity.

## Public Attrib

<a name="structatlas_1_1renderer__content_1_1pipeline__cache_1_1entry_1ae6fe546e3590e2a0a72c123ed39606cd"></a>

### `description`

```cpp
renderer::pipeline_description atlas::renderer_content::pipeline_cache::entry::description
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/renderer_content/include/atlas/renderer_content/gpu_content.hpp#L60)

Exact source, entries and render state key.

<a name="structatlas_1_1renderer__content_1_1pipeline__cache_1_1entry_1a17e300505ff9c5983b7694aa5843d307"></a>

### `pipeline`

```cpp
renderer::pipeline_handle atlas::renderer_content::pipeline_cache::entry::pipeline
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/renderer_content/include/atlas/renderer_content/gpu_content.hpp#L62)

Native pipeline owned until cache clear/destruction.

