# atlas::streaming::storage_mount

[Library index](library-streaming)

[Source](https://github.com/ocarizr/atlas-ui/blob/2243c4173e59aa1598e50dea2fe660efa8147ddc/libs/streaming/include/atlas/streaming/catalog_streamer.hpp#L29)

Candidate mount data built by loose-source or package bootstrap infrastructure.

## Public Attrib

<a name="structatlas_1_1streaming_1_1storage__mount_1a00f2802e327687ff465a082c610372b5"></a>

### `sources`

```cpp
asset_catalog atlas::streaming::storage_mount::sources
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2243c4173e59aa1598e50dea2fe660efa8147ddc/libs/streaming/include/atlas/streaming/catalog_streamer.hpp#L39)

Authorized loose sources or pinned immutable memory.

<a name="structatlas_1_1streaming_1_1storage__mount_1a402b960cb428226ed8633e513c49eb01"></a>

### `routes`

```cpp
std::vector<asset_route> atlas::streaming::storage_mount::routes
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2243c4173e59aa1598e50dea2fe660efa8147ddc/libs/streaming/include/atlas/streaming/catalog_streamer.hpp#L40)

Exactly one route per catalog record.

## Public Func

<a name="structatlas_1_1streaming_1_1storage__mount_1ac2a86358f4066cde287240fad73e352d"></a>

### `storage_mount`

```cpp
atlas::streaming::storage_mount::storage_mount()=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2243c4173e59aa1598e50dea2fe660efa8147ddc/libs/streaming/include/atlas/streaming/catalog_streamer.hpp#L31)

Start with no backing sources or routes.

<a name="structatlas_1_1streaming_1_1storage__mount_1aa4b077f50519c2f361256b3247701f54"></a>

### `storage_mount`

```cpp
atlas::streaming::storage_mount::storage_mount(asset_catalog backing, std::vector< asset_route > entries)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2243c4173e59aa1598e50dea2fe660efa8147ddc/libs/streaming/include/atlas/streaming/catalog_streamer.hpp#L32)

Own prepared data.

<a name="structatlas_1_1streaming_1_1storage__mount_1aee339540bfc1c4a5d667c335ad7d73ef"></a>

### `storage_mount`

```cpp
atlas::streaming::storage_mount::storage_mount(const storage_mount &)=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2243c4173e59aa1598e50dea2fe660efa8147ddc/libs/streaming/include/atlas/streaming/catalog_streamer.hpp#L33)

Copy candidate metadata.

<a name="structatlas_1_1streaming_1_1storage__mount_1ad0276cc845c03b093764bd077d2cdbf0"></a>

### `storage_mount`

```cpp
atlas::streaming::storage_mount::storage_mount(storage_mount &&) =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2243c4173e59aa1598e50dea2fe660efa8147ddc/libs/streaming/include/atlas/streaming/catalog_streamer.hpp#L34)

Transfer candidate metadata.

<a name="structatlas_1_1streaming_1_1storage__mount_1ab7cd0331da516d3653bc5578f182cf80"></a>

### `operator=`

```cpp
storage_mount & atlas::streaming::storage_mount::operator=(const storage_mount &)=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2243c4173e59aa1598e50dea2fe660efa8147ddc/libs/streaming/include/atlas/streaming/catalog_streamer.hpp#L35)

Copy candidate metadata.

<a name="structatlas_1_1streaming_1_1storage__mount_1afad6470771aab35aee258c79e4984901"></a>

### `operator=`

```cpp
storage_mount & atlas::streaming::storage_mount::operator=(storage_mount &&) =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2243c4173e59aa1598e50dea2fe660efa8147ddc/libs/streaming/include/atlas/streaming/catalog_streamer.hpp#L37)

Transfer candidate data.

