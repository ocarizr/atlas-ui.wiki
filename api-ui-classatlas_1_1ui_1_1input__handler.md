# atlas::ui::input_handler

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/b661158bfe7bf61b47b2c0bb216a7e8f5484227f/libs/ui/include/atlas/ui/input_session.hpp#L100)

Retained adapter for native behavior and future Lua dispatch.

## Public Func

<a name="classatlas_1_1ui_1_1input__handler_1a9c7fd74874463ce924f9884de9c03676"></a>

### `~input_handler`

```cpp
virtual atlas::ui::input_handler::~input_handler()=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b661158bfe7bf61b47b2c0bb216a7e8f5484227f/libs/ui/include/atlas/ui/input_session.hpp#L103)

Retained through callback/cleanup delivery.

<a name="classatlas_1_1ui_1_1input__handler_1a9e70d46f5fd71a6de3098859e804d114"></a>

### `on_event`

```cpp
virtual event_response atlas::ui::input_handler::on_event(const routed_event &event, command_buffer &commands)=0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b661158bfe7bf61b47b2c0bb216a7e8f5484227f/libs/ui/include/atlas/ui/input_session.hpp#L105)

Produce bounded commands; heavy work belongs to later joined phases.

Produce bounded commands on the owner; expensive work belongs to later joined phases.

