# atlas::ui_mvvm::action_handler

[Library index](library-ui_mvvm)

[Source](https://github.com/ocarizr/atlas-ui/blob/0f21f5e4a04da60da97b005e75d550a19c417fdf/libs/ui_mvvm/include/atlas/ui_mvvm/action_handler.hpp#L23)

Generic input handler; fields/action mappings require no per-ViewModel native subclass.

## Public Func

<a name="classatlas_1_1ui__mvvm_1_1action__handler_1af9f6292ae4abd51aee0a4fdb9b06cec7"></a>

### `action_handler`

```cpp
atlas::ui_mvvm::action_handler::action_handler(std::shared_ptr< mvvm::view_model > model, std::span< const action_binding_definition > bindings, diagnostics::services destinations={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0f21f5e4a04da60da97b005e75d550a19c417fdf/libs/ui_mvvm/include/atlas/ui_mvvm/action_handler.hpp#L26)

Copy/validate at most 64 authored routes.

<a name="classatlas_1_1ui__mvvm_1_1action__handler_1a3ef33450d7dad11904b665ba976a5657"></a>

### `~action_handler`

```cpp
atlas::ui_mvvm::action_handler::~action_handler() override
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0f21f5e4a04da60da97b005e75d550a19c417fdf/libs/ui_mvvm/include/atlas/ui_mvvm/action_handler.hpp#L30)

Owner-only cleanup; no model callbacks on destruction.

<a name="classatlas_1_1ui__mvvm_1_1action__handler_1a3e826d2cc6d0f05bb877aa325f3ae2b3"></a>

### `on_event`

```cpp
ui::event_response atlas::ui_mvvm::action_handler::on_event(const ui::routed_event &event, ui::command_buffer &commands) override
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0f21f5e4a04da60da97b005e75d550a19c417fdf/libs/ui_mvvm/include/atlas/ui_mvvm/action_handler.hpp#L32)

Enqueue matching action demands at the serial UI callback boundary.

Enqueue matching model actions; frame synchronization/flush remains caller-owned.

