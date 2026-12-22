# atlas::render_host::loop_statistics

[Library index](library-render_host)

[Source](https://github.com/ocarizr/atlas-ui/blob/7835cb394208bcf116ec4aa66f5c896ce618cc91/libs/render_host/include/atlas/render_host/render_loop.hpp#L25)

Thread-safe observational handoff counters.

## Public Attrib

<a name="structatlas_1_1render__host_1_1loop__statistics_1a47187516c61edcb27b20d5f0bcdb9c17"></a>

### `accepted`

```cpp
std::uint64_t atlas::render_host::loop_statistics::accepted = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/7835cb394208bcf116ec4aa66f5c896ce618cc91/libs/render_host/include/atlas/render_host/render_loop.hpp#L27)

Successfully admitted identities.

<a name="structatlas_1_1render__host_1_1loop__statistics_1ac40f2e6c58b13d9a6ef6cdcaa865546a"></a>

### `completed`

```cpp
std::uint64_t atlas::render_host::loop_statistics::completed = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/7835cb394208bcf116ec4aa66f5c896ce618cc91/libs/render_host/include/atlas/render_host/render_loop.hpp#L28)

Successfully processed snapshots.

<a name="structatlas_1_1render__host_1_1loop__statistics_1aab57ff31ced488b11d839530b57a7433"></a>

### `failed`

```cpp
std::uint64_t atlas::render_host::loop_statistics::failed = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/7835cb394208bcf116ec4aa66f5c896ce618cc91/libs/render_host/include/atlas/render_host/render_loop.hpp#L29)

Accepted snapshots whose render body failed.

<a name="structatlas_1_1render__host_1_1loop__statistics_1a83232ba329f9c205be3b25d31032acaf"></a>

### `discarded`

```cpp
std::uint64_t atlas::render_host::loop_statistics::discarded = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/7835cb394208bcf116ec4aa66f5c896ce618cc91/libs/render_host/include/atlas/render_host/render_loop.hpp#L30)

Queued snapshots discarded after a render failure.

<a name="structatlas_1_1render__host_1_1loop__statistics_1a119a1451bcde72d339922a0bb749ed02"></a>

### `queued`

```cpp
std::size_t atlas::render_host::loop_statistics::queued = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/7835cb394208bcf116ec4aa66f5c896ce618cc91/libs/render_host/include/atlas/render_host/render_loop.hpp#L31)

Currently queued snapshots.

<a name="structatlas_1_1render__host_1_1loop__statistics_1a3b59ed6bf7af70ef243e3b36be5de63d"></a>

### `peak_queued`

```cpp
std::size_t atlas::render_host::loop_statistics::peak_queued = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/7835cb394208bcf116ec4aa66f5c896ce618cc91/libs/render_host/include/atlas/render_host/render_loop.hpp#L32)

Highest observed pending count.

