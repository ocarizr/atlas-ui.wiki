# atlas::ui_images::image_cache

[Library index](library-ui_images)

[Source](https://github.com/ocarizr/atlas-ui/blob/8569668d2abee73d6dfff77995c0e15bac4d23a1/libs/ui_images/include/atlas/ui_images/image_cache.hpp#L58)

Explicit cache lifetime/admission; no automatic eviction of caller-owned keys.

## Public Func

<a name="classatlas_1_1ui__images_1_1image__cache_1a7e9a70ceda5e038213f7193c325f3889"></a>

### `image_cache`

```cpp
atlas::ui_images::image_cache::image_cache(streaming::asset_streamer &streamer, std::shared_ptr< const renderer_content::image_decoder > decoder, image_cache_limits limits={}, std::shared_ptr< std::pmr::memory_resource > memory={}, diagnostics::services destinations={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8569668d2abee73d6dfff77995c0e15bac4d23a1/libs/ui_images/include/atlas/ui_images/image_cache.hpp#L61)

Reuse streamer ready jobs.

<a name="classatlas_1_1ui__images_1_1image__cache_1a5f08ddb091e25e16675d2a12350fe750"></a>

### `~image_cache`

```cpp
atlas::ui_images::image_cache::~image_cache()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8569668d2abee73d6dfff77995c0e15bac4d23a1/libs/ui_images/include/atlas/ui_images/image_cache.hpp#L66)

Cancel accepted requests without worker waits; streamer must drain later.

<a name="classatlas_1_1ui__images_1_1image__cache_1a7edf81151e12ba035fa5784d23609bc8"></a>

### `image_cache`

```cpp
atlas::ui_images::image_cache::image_cache(const image_cache &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8569668d2abee73d6dfff77995c0e15bac4d23a1/libs/ui_images/include/atlas/ui_images/image_cache.hpp#L67)

One coordinator owns mutable request state.

<a name="classatlas_1_1ui__images_1_1image__cache_1af2b826505c84afdd7697bfe6158df5c9"></a>

### `operator=`

```cpp
image_cache & atlas::ui_images::image_cache::operator=(const image_cache &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8569668d2abee73d6dfff77995c0e15bac4d23a1/libs/ui_images/include/atlas/ui_images/image_cache.hpp#L68)

Never duplicate lifecycle ownership.

<a name="classatlas_1_1ui__images_1_1image__cache_1a072e9600d21d159e49c32f9e41a690ac"></a>

### `request`

```cpp
std::uint64_t atlas::ui_images::image_cache::request(streaming::read_request source, renderer_content::image_limits limits={4096, 16ULL *1024 *1024})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8569668d2abee73d6dfff77995c0e15bac4d23a1/libs/ui_images/include/atlas/ui_images/image_cache.hpp#L70)

Reserve a decoded ceiling before admission and return a distinct identity.

Reserve the per-image ceiling before admission; repeated requests are explicit identities.

<a name="classatlas_1_1ui__images_1_1image__cache_1a3de4cad14ee4a353e3973ff9b1fd481c"></a>

### `poll`

```cpp
void atlas::ui_images::image_cache::poll()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8569668d2abee73d6dfff77995c0e15bac4d23a1/libs/ui_images/include/atlas/ui_images/image_cache.hpp#L73)

Consume only ready completions; original failures become observable state.

<a name="classatlas_1_1ui__images_1_1image__cache_1aa04ea753ce8c0509613cfc8a8066fa70"></a>

### `cancel`

```cpp
void atlas::ui_images::image_cache::cancel(std::uint64_t key)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8569668d2abee73d6dfff77995c0e15bac4d23a1/libs/ui_images/include/atlas/ui_images/image_cache.hpp#L74)

Suppress publication and request real storage cancellation.

<a name="classatlas_1_1ui__images_1_1image__cache_1a0fc5f002c69f6a6f0bb978517c66ea67"></a>

### `release`

```cpp
void atlas::ui_images::image_cache::release(std::uint64_t key)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8569668d2abee73d6dfff77995c0e15bac4d23a1/libs/ui_images/include/atlas/ui_images/image_cache.hpp#L75)

Cancel/remove; retained frames/jobs keep budget charges.

<a name="classatlas_1_1ui__images_1_1image__cache_1a2cc1c53c409c192a37c88fbf440197ac"></a>

### `snapshot`

```cpp
image_frame atlas::ui_images::image_cache::snapshot() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8569668d2abee73d6dfff77995c0e15bac4d23a1/libs/ui_images/include/atlas/ui_images/image_cache.hpp#L76)

Capture current states without implicitly polling.

<a name="classatlas_1_1ui__images_1_1image__cache_1a7d88a5d775c543a02766cae9c0a844a3"></a>

### `statistics`

```cpp
image_cache_statistics atlas::ui_images::image_cache::statistics() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8569668d2abee73d6dfff77995c0e15bac4d23a1/libs/ui_images/include/atlas/ui_images/image_cache.hpp#L77)

Owner-thread ledger observation.

