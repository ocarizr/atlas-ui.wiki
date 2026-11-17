# atlas::window::presentation_target

[Library index](library-window)

[Source](https://github.com/ocarizr/atlas-ui/blob/0329606b84469bc63b7e1580f8d3f272e27ab5ea/libs/window/include/atlas/window/window.hpp#L42)

Cross-thread presentation lease; keep its window alive and pumping until render shutdown.

## Friend

<a name="classatlas_1_1window_1_1presentation__target_1ad2431c7fa78ddb78ce184a75ba3d86f1"></a>

### `detail::window_access`

```cpp
friend class detail::window_access
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0329606b84469bc63b7e1580f8d3f272e27ab5ea/libs/window/include/atlas/window/window.hpp#L53)

Native bridge without public SDK handles.

## Public Func

<a name="classatlas_1_1window_1_1presentation__target_1a09c131dc3ae61f728cf3460c84f6dff4"></a>

### `state`

```cpp
window_state atlas::window::presentation_target::state() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0329606b84469bc63b7e1580f8d3f272e27ab5ea/libs/window/include/atlas/window/window.hpp#L46)

Read a synchronized snapshot without dispatching native messages.

