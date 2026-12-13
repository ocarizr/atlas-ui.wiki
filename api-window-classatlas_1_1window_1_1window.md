# atlas::window::window

[Library index](library-window)

[Source](https://github.com/ocarizr/atlas-ui/blob/08b97cdc16491ed4afc724ad82df3592e14eb799/libs/window/include/atlas/window/window.hpp#L59)

Thread-affine window; presentation surfaces can retain its native lifetime.

## Friend

<a name="classatlas_1_1window_1_1window_1ad2431c7fa78ddb78ce184a75ba3d86f1"></a>

### `detail::window_access`

```cpp
friend class detail::window_access
```

[Source](https://github.com/ocarizr/atlas-ui/blob/08b97cdc16491ed4afc724ad82df3592e14eb799/libs/window/include/atlas/window/window.hpp#L82)



## Public Func

<a name="classatlas_1_1window_1_1window_1a609d97d33d0117daa022a422f91c2dd7"></a>

### `window`

```cpp
atlas::window::window::window(const window_options &options={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/08b97cdc16491ed4afc724ad82df3592e14eb799/libs/window/include/atlas/window/window.hpp#L62)

Create on the calling thread.

<a name="classatlas_1_1window_1_1window_1a80b3bd3afc34b7f5890434d1ff0075ca"></a>

### `~window`

```cpp
atlas::window::window::~window()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/08b97cdc16491ed4afc724ad82df3592e14eb799/libs/window/include/atlas/window/window.hpp#L63)

Release on the creating thread after presentation surfaces.

<a name="classatlas_1_1window_1_1window_1a71bf18dc7b50214311fcfd3ab9aed7fe"></a>

### `window`

```cpp
atlas::window::window::window(const window &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/08b97cdc16491ed4afc724ad82df3592e14eb799/libs/window/include/atlas/window/window.hpp#L65)

Preserve unique, thread-affine ownership; copying is forbidden.

<a name="classatlas_1_1window_1_1window_1a1846f31b4c7e58d740271cb902c611df"></a>

### `operator=`

```cpp
window & atlas::window::window::operator=(const window &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/08b97cdc16491ed4afc724ad82df3592e14eb799/libs/window/include/atlas/window/window.hpp#L67)

Preserve unique, thread-affine ownership; copying is forbidden.

<a name="classatlas_1_1window_1_1window_1a8dcb0a13b888423e23424f5796d3ba92"></a>

### `poll_events`

```cpp
window_state atlas::window::window::poll_events()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/08b97cdc16491ed4afc724ad82df3592e14eb799/libs/window/include/atlas/window/window.hpp#L68)

Dispatch pending messages on the owner thread.

<a name="classatlas_1_1window_1_1window_1a5d3b4e09d0ea069804d61ee203aec137"></a>

### `take_input`

```cpp
input::event_batch atlas::window::window::take_input()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/08b97cdc16491ed4afc724ad82df3592e14eb799/libs/window/include/atlas/window/window.hpp#L70)

Drain already-dispatched portable packets on the owner thread.

<a name="classatlas_1_1window_1_1window_1ad7531b650fef8540f6240e44e239976a"></a>

### `state`

```cpp
window_state atlas::window::window::state() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/08b97cdc16491ed4afc724ad82df3592e14eb799/libs/window/include/atlas/window/window.hpp#L71)

Read the current native state on the owner thread.

<a name="classatlas_1_1window_1_1window_1a67ffb07770b1079e5d73ab602c8ba431"></a>

### `share_presentation`

```cpp
presentation_target atlas::window::window::share_presentation()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/08b97cdc16491ed4afc724ad82df3592e14eb799/libs/window/include/atlas/window/window.hpp#L73)

Publish a lease for a dedicated graphics coordinator.

<a name="classatlas_1_1window_1_1window_1ada6a82f9b5ee1f47e58f2b75cbd7dcea"></a>

### `resize`

```cpp
void atlas::window::window::resize(std::uint32_t width, std::uint32_t height)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/08b97cdc16491ed4afc724ad82df3592e14eb799/libs/window/include/atlas/window/window.hpp#L74)

Set a nonzero client extent.

<a name="classatlas_1_1window_1_1window_1a649b0c6d2554342d35e6585a63eddd3f"></a>

### `request_close`

```cpp
void atlas::window::window::request_close()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/08b97cdc16491ed4afc724ad82df3592e14eb799/libs/window/include/atlas/window/window.hpp#L75)

Mark closed and hide without invalidating retained surfaces.

<a name="classatlas_1_1window_1_1window_1a107d44f76ba881be409a2d2d9024735f"></a>

### `cancel_close`

```cpp
void atlas::window::window::cancel_close()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/08b97cdc16491ed4afc724ad82df3592e14eb799/libs/window/include/atlas/window/window.hpp#L76)

Cancel a close request and restore the configured window visibility.

<a name="classatlas_1_1window_1_1window_1abc9b56845527b36cb9842305af3a0ea3"></a>

### `wait_for_events`

```cpp
void atlas::window::window::wait_for_events(std::uint32_t timeout_ms=100)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/08b97cdc16491ed4afc724ad82df3592e14eb799/libs/window/include/atlas/window/window.hpp#L78)

Sleep the coordinator, never a job worker.

