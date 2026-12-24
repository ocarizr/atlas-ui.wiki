# atlas::accessibility::channel

[Library index](library-accessibility)

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/accessibility/include/atlas/accessibility/channel.hpp#L132)

Thread-safe read/request endpoint; publication/draining belong to its creating thread.

## Public Func

<a name="classatlas_1_1accessibility_1_1channel_1a90b55d062e2843a3e82e4a998afe6664"></a>

### `channel`

```cpp
atlas::accessibility::channel::channel(diagnostics::services sinks={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/accessibility/include/atlas/accessibility/channel.hpp#L135)

Use the default budgets.

<a name="classatlas_1_1accessibility_1_1channel_1af45101b0a821bc53450b5c527c4e21f1"></a>

### `~channel`

```cpp
atlas::accessibility::channel::~channel()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/accessibility/include/atlas/accessibility/channel.hpp#L139)

Disconnect native clients; no callbacks.

<a name="classatlas_1_1accessibility_1_1channel_1a04feb1967b3d02aa5d0274f2411d85fb"></a>

### `channel`

```cpp
atlas::accessibility::channel::channel(const channel &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/accessibility/include/atlas/accessibility/channel.hpp#L140)

One publication owner.

<a name="classatlas_1_1accessibility_1_1channel_1a729f4dde8124a39e054dd3437a98eeb3"></a>

### `operator=`

```cpp
channel & atlas::accessibility::channel::operator=(const channel &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/accessibility/include/atlas/accessibility/channel.hpp#L141)

One publication owner.

<a name="classatlas_1_1accessibility_1_1channel_1a2bcad3f1ee144b974a148b298bbc272a"></a>

### `publish`

```cpp
channel_result< void > atlas::accessibility::channel::publish(std::vector< node > nodes)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/accessibility/include/atlas/accessibility/channel.hpp#L143)

Atomically replace the current view. Rejection preserves pending requests.

<a name="classatlas_1_1accessibility_1_1channel_1ac1f0f46776b8b6b7de1f53c64bd0efd7"></a>

### `read`

```cpp
std::shared_ptr< const snapshot > atlas::accessibility::channel::read() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/accessibility/include/atlas/accessibility/channel.hpp#L144)

Any-thread immutable observation.

<a name="classatlas_1_1accessibility_1_1channel_1a9c543d432e3096bf7de3ecb794bf133c"></a>

### `request`

```cpp
bool atlas::accessibility::channel::request(accessibility::request value)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/accessibility/include/atlas/accessibility/channel.hpp#L145)

Any-thread bounded admission; false if invalid.

<a name="classatlas_1_1accessibility_1_1channel_1a05a201e9785e51dfe259130643f345ba"></a>

### `take_requests`

```cpp
channel_result< std::vector< accessibility::request > > atlas::accessibility::channel::take_requests()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/accessibility/include/atlas/accessibility/channel.hpp#L147)

Revalidate and drain on the owner. Wrong-thread attempts preserve the queue.

<a name="classatlas_1_1accessibility_1_1channel_1a43d521744f0fbb707d8474d86da5a6bb"></a>

### `close`

```cpp
channel_result< void > atlas::accessibility::channel::close()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/accessibility/include/atlas/accessibility/channel.hpp#L149)

Idempotent owner disconnect cancels queued work and rejects future publication.

## Public Static Func

<a name="classatlas_1_1accessibility_1_1channel_1aeaa8c9097d7ff0a068a86fd46702429e"></a>

### `create`

```cpp
static channel_result< std::shared_ptr< channel > > atlas::accessibility::channel::create(limits bounds, diagnostics::services sinks={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/accessibility/include/atlas/accessibility/channel.hpp#L138)

Validate custom budgets before allocating the endpoint or its queue.

