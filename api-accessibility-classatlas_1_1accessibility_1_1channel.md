# atlas::accessibility::channel

[Library index](library-accessibility)

[Source](https://github.com/ocarizr/atlas-ui/blob/40026fa8158aaa9680ffecb7927f59f414fc4266/libs/accessibility/include/atlas/accessibility/channel.hpp#L110)

Thread-safe read/request endpoint; publication/draining belong to its creating thread.

## Public Func

<a name="classatlas_1_1accessibility_1_1channel_1abd69c09310c73a51b63085539035f9bf"></a>

### `channel`

```cpp
atlas::accessibility::channel::channel(limits bounds={}, diagnostics::services sinks={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/40026fa8158aaa9680ffecb7927f59f414fc4266/libs/accessibility/include/atlas/accessibility/channel.hpp#L113)

Validate budgets.

<a name="classatlas_1_1accessibility_1_1channel_1af45101b0a821bc53450b5c527c4e21f1"></a>

### `~channel`

```cpp
atlas::accessibility::channel::~channel()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/40026fa8158aaa9680ffecb7927f59f414fc4266/libs/accessibility/include/atlas/accessibility/channel.hpp#L114)

Disconnect native clients; no callbacks.

<a name="classatlas_1_1accessibility_1_1channel_1a04feb1967b3d02aa5d0274f2411d85fb"></a>

### `channel`

```cpp
atlas::accessibility::channel::channel(const channel &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/40026fa8158aaa9680ffecb7927f59f414fc4266/libs/accessibility/include/atlas/accessibility/channel.hpp#L115)

One publication owner.

<a name="classatlas_1_1accessibility_1_1channel_1a729f4dde8124a39e054dd3437a98eeb3"></a>

### `operator=`

```cpp
channel & atlas::accessibility::channel::operator=(const channel &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/40026fa8158aaa9680ffecb7927f59f414fc4266/libs/accessibility/include/atlas/accessibility/channel.hpp#L116)

One publication owner.

<a name="classatlas_1_1accessibility_1_1channel_1a481c26122716eb04d7fffc5cec1f664a"></a>

### `publish`

```cpp
void atlas::accessibility::channel::publish(std::vector< node > nodes)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/40026fa8158aaa9680ffecb7927f59f414fc4266/libs/accessibility/include/atlas/accessibility/channel.hpp#L117)

Validate then atomically replace current view.

<a name="classatlas_1_1accessibility_1_1channel_1ac1f0f46776b8b6b7de1f53c64bd0efd7"></a>

### `read`

```cpp
std::shared_ptr< const snapshot > atlas::accessibility::channel::read() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/40026fa8158aaa9680ffecb7927f59f414fc4266/libs/accessibility/include/atlas/accessibility/channel.hpp#L118)

Any-thread immutable observation.

<a name="classatlas_1_1accessibility_1_1channel_1a9c543d432e3096bf7de3ecb794bf133c"></a>

### `request`

```cpp
bool atlas::accessibility::channel::request(accessibility::request value)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/40026fa8158aaa9680ffecb7927f59f414fc4266/libs/accessibility/include/atlas/accessibility/channel.hpp#L119)

Any-thread bounded admission; false if invalid.

<a name="classatlas_1_1accessibility_1_1channel_1ae9f97836080c987c0df27831b5e74c47"></a>

### `take_requests`

```cpp
std::vector< accessibility::request > atlas::accessibility::channel::take_requests()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/40026fa8158aaa9680ffecb7927f59f414fc4266/libs/accessibility/include/atlas/accessibility/channel.hpp#L120)

Owner drain revalidates latest state.

<a name="classatlas_1_1accessibility_1_1channel_1aebc0b25ae5a7f1470fc5d499e0b93a03"></a>

### `close`

```cpp
void atlas::accessibility::channel::close()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/40026fa8158aaa9680ffecb7927f59f414fc4266/libs/accessibility/include/atlas/accessibility/channel.hpp#L121)

Owner disconnect cancels queued work and rejects future publication.

