# atlas::render_host

[Library index](library-render_host)

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/render_host/include/atlas/render_host/render_loop.hpp#L14)



- [atlas::render_host::loop_error](api-render_host-structatlas_1_1render__host_1_1loop__error)

- [atlas::render_host::loop_options](api-render_host-structatlas_1_1render__host_1_1loop__options)

- [atlas::render_host::loop_statistics](api-render_host-structatlas_1_1render__host_1_1loop__statistics)

- [atlas::render_host::frame_channel](api-render_host-structatlas_1_1render__host_1_1frame__channel)

- [atlas::render_host::empty_packet](api-render_host-structatlas_1_1render__host_1_1empty__packet)

## Enum

<a name="render__loop_8hpp_1aa5df0752b6748a9496458b3ad50d03d4"></a>

### `loop_phase`

```cpp
loop_phase
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/render_host/include/atlas/render_host/render_loop.hpp#L17)

Worker boundary at which the first failure originated.

<a name="render__loop_8hpp_1aa5df0752b6748a9496458b3ad50d03d4a7c6c2e5d48ab37a007cbf70d3ea25fa4"></a>

#### `pending`

The worker has not published a terminal outcome.

<a name="render__loop_8hpp_1aa5df0752b6748a9496458b3ad50d03d4a9549dd6065d019211460c59a86dd6536"></a>

#### `factory`

Construct the render handler.

<a name="render__loop_8hpp_1aa5df0752b6748a9496458b3ad50d03d4a9e5f0bb330344d580b9e30d338d6ab6d"></a>

#### `render`

Consume a single accepted snapshot.

<a name="render__loop_8hpp_1aa5df0752b6748a9496458b3ad50d03d4abe2bb77e0e1f927dcb4c2b2c254e1468"></a>

#### `drain`

Finish outstanding graphics work.

<a name="render__loop_8hpp_1aa5df0752b6748a9496458b3ad50d03d4a5924f03a95ee6f7277e5bdd1e81b8fdc"></a>

#### `shutdown`

Final handler checks and teardown.

<a name="render__loop_8hpp_1a5b94ee5b53e6436263227db04ea6e0a6"></a>

### `loop_errc`

```cpp
loop_errc
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/render_host/include/atlas/render_host/render_loop.hpp#L27)

Bounded render-host cause, independent of any retained legacy exception.

<a name="render__loop_8hpp_1a5b94ee5b53e6436263227db04ea6e0a6ae70f87ee6c385d23a8bb04087aca2025"></a>

#### `not_ready`

Completion is still pending.

<a name="render__loop_8hpp_1a5b94ee5b53e6436263227db04ea6e0a6a4286df43bdb7db44a5dc81e7711580af"></a>

#### `missing_handler`

The factory returned an empty pointer.

<a name="render__loop_8hpp_1a5b94ee5b53e6436263227db04ea6e0a6a69fb42965f6faa270326ea477471f2ab"></a>

#### `legacy_exception`

A callback unwound at the indicated phase.

## Typedef

<a name="render__loop_8hpp_1ab0ff0a7c164a3cda789ff271cba59585"></a>

### `loop_result`

```cpp
using atlas::render_host::loop_result = atlas::result<void, loop_error>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/render_host/include/atlas/render_host/render_loop.hpp#L42)

Repeatable coordinator observation.

<a name="render__loop_8hpp_1aeeb7bcfb8753c2e76b11194dc5e4bb5a"></a>

### `frame_snapshot`

```cpp
using atlas::render_host::frame_snapshot = frame_channel<empty_packet>::snapshot
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/render_host/include/atlas/render_host/render_loop.hpp#L249)

Window-only snapshot.

<a name="render__loop_8hpp_1ae3a69a451367d80b2d3429f3a3f12fb8"></a>

### `frame_handler`

```cpp
using atlas::render_host::frame_handler = frame_channel<empty_packet>::handler
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/render_host/include/atlas/render_host/render_loop.hpp#L250)

Window-only handler.

<a name="render__loop_8hpp_1aefe9f1f77f32e22494797e842c625264"></a>

### `frame_factory`

```cpp
using atlas::render_host::frame_factory = frame_channel<empty_packet>::factory
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/render_host/include/atlas/render_host/render_loop.hpp#L251)

Window-only factory.

<a name="render__loop_8hpp_1abf02fe5a8eb8412dfa6461e37650b647"></a>

### `render_loop`

```cpp
using atlas::render_host::render_loop = frame_channel<empty_packet>::loop
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/render_host/include/atlas/render_host/render_loop.hpp#L252)

Window-only coordinator.

