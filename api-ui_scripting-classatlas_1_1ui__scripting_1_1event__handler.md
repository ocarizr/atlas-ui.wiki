# atlas::ui_scripting::event_handler

[Library index](library-ui_scripting)

[Source](https://github.com/ocarizr/atlas-ui/blob/35c22af791deeecabbae8235bf41ecdaac97e0fe/libs/ui_scripting/include/atlas/ui_scripting/event_handler.hpp#L14)

Forward UI events to named handlers; model demands remain deferred until sync points.

## Public Func

<a name="classatlas_1_1ui__scripting_1_1event__handler_1a2ec92ce2ed083f3a097ab3b179b6bbb2"></a>

### `event_handler`

```cpp
atlas::ui_scripting::event_handler::event_handler(std::shared_ptr< scripting::session > behavior, diagnostics::services destinations={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/35c22af791deeecabbae8235bf41ecdaac97e0fe/libs/ui_scripting/include/atlas/ui_scripting/event_handler.hpp#L17)

Retain behavior owner.

<a name="classatlas_1_1ui__scripting_1_1event__handler_1a2fe9e0e09a575ef2ee2f2dc346468a6f"></a>

### `~event_handler`

```cpp
atlas::ui_scripting::event_handler::~event_handler() override
```

[Source](https://github.com/ocarizr/atlas-ui/blob/35c22af791deeecabbae8235bf41ecdaac97e0fe/libs/ui_scripting/include/atlas/ui_scripting/event_handler.hpp#L19)

Release on the VM owner outside event dispatch.

<a name="classatlas_1_1ui__scripting_1_1event__handler_1a45e15d61a4bce5e69157af7b055a79e7"></a>

### `event_handler`

```cpp
atlas::ui_scripting::event_handler::event_handler(std::shared_ptr< scripting::domain > runtime, scripting::instance_handle instance, diagnostics::services destinations={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/35c22af791deeecabbae8235bf41ecdaac97e0fe/libs/ui_scripting/include/atlas/ui_scripting/event_handler.hpp#L20)

Retain one generation-validated domain target.

<a name="classatlas_1_1ui__scripting_1_1event__handler_1ab57228f596b4762a8c1c59d89eeadc8f"></a>

### `on_event`

```cpp
ui::event_response atlas::ui_scripting::event_handler::on_event(const ui::routed_event &event, ui::command_buffer &commands) override
```

[Source](https://github.com/ocarizr/atlas-ui/blob/35c22af791deeecabbae8235bf41ecdaac97e0fe/libs/ui_scripting/include/atlas/ui_scripting/event_handler.hpp#L24)

Forward the event vocabulary and scalar metadata on the owning thread.

Dispatch the lifecycle name with scalar input metadata; no direct tree mutation.

