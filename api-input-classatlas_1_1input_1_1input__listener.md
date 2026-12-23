# atlas::input::input_listener

[Library index](library-input)

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/input/include/atlas/input/input_system.hpp#L99)

Borrowed synchronous observer; handlers must not wait for input or I/O.

## Public Func

<a name="classatlas_1_1input_1_1input__listener_1ab4f0ddb34d7814d56187e6f5e953e70d"></a>

### `~input_listener`

```cpp
virtual atlas::input::input_listener::~input_listener()=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/input/include/atlas/input/input_system.hpp#L102)

Borrowed only for synchronous dispatch.

<a name="classatlas_1_1input_1_1input__listener_1ad42d6894f2eb2f866df792f604ef8bee"></a>

### `on_input`

```cpp
virtual void atlas::input::input_listener::on_input(const event &)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/input/include/atlas/input/input_system.hpp#L104)

Optional normalized raw event delivery.

<a name="classatlas_1_1input_1_1input__listener_1ad4287525cc57e03059eb1575e95063e4"></a>

### `on_action`

```cpp
virtual void atlas::input::input_listener::on_action(const action_event &)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/input/include/atlas/input/input_system.hpp#L108)

Optional semantic state transition delivery.

