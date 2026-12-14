# atlas::ui::drag_event

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/ui/include/atlas/ui/drag_drop.hpp#L88)

Value-only metadata delivered with drag lifecycle events.

## Public Attrib

<a name="structatlas_1_1ui_1_1drag__event_1a4abea6ff1a6e61d9635b60a9ed3b1462"></a>

### `source`

```cpp
element_handle atlas::ui::drag_event::source
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/ui/include/atlas/ui/drag_drop.hpp#L90)

Full source identity.

<a name="structatlas_1_1ui_1_1drag__event_1a1a2bf346993862dff5a205fba5717be2"></a>

### `target`

```cpp
element_handle atlas::ui::drag_event::target
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/ui/include/atlas/ui/drag_drop.hpp#L91)

Current negotiated destination, or empty.

<a name="structatlas_1_1ui_1_1drag__event_1a791afc758ba8c65a133582758d1ee653"></a>

### `payload`

```cpp
drag_payload atlas::ui::drag_event::payload
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/ui/include/atlas/ui/drag_drop.hpp#L92)

Retained immutable values.

<a name="structatlas_1_1ui_1_1drag__event_1a28aa126b4b39f9909f03ff361a03003f"></a>

### `operation`

```cpp
drag_operation atlas::ui::drag_event::operation = drag_operation::none
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/ui/include/atlas/ui/drag_drop.hpp#L93)

Negotiated choice.

<a name="structatlas_1_1ui_1_1drag__event_1aac4b9876027412db118d0fc71d58013d"></a>

### `reason`

```cpp
drag_cancel_reason atlas::ui::drag_event::reason = drag_cancel_reason::none
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/ui/include/atlas/ui/drag_drop.hpp#L94)

Terminal cancellation detail.

<a name="structatlas_1_1ui_1_1drag__event_1ae3b5f34053de2754b97047699ff2b486"></a>

### `transfer`

```cpp
std::uint64_t atlas::ui::drag_event::transfer = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/ui/include/atlas/ui/drag_drop.hpp#L95)

Nonreused confirmation ticket when a drop is pending.

<a name="structatlas_1_1ui_1_1drag__event_1a3f48e6553622d0a1fde0bad461ecbbc8"></a>

### `frame`

```cpp
std::uint64_t atlas::ui::drag_event::frame = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c5cbf73e21bb387f863094440f233b2d9dfc881/libs/ui/include/atlas/ui/drag_drop.hpp#L96)

Window drag-domain frame, independent of local view counters.

