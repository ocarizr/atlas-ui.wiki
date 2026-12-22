# atlas::ui_mvvm::action_binding_definition

[Library index](library-ui_mvvm)

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui_mvvm/include/atlas/ui_mvvm/action_handler.hpp#L11)

Serializable binding data; UI document persistence remains the UI content boundary.

## Public Attrib

<a name="structatlas_1_1ui__mvvm_1_1action__binding__definition_1a0c2b83f9d5e0253ba4109e4863b6c282"></a>

### `event`

```cpp
ui::event_kind atlas::ui_mvvm::action_binding_definition::event = ui::event_kind::pointer_up
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui_mvvm/include/atlas/ui_mvvm/action_handler.hpp#L13)

Authored UI trigger.

<a name="structatlas_1_1ui__mvvm_1_1action__binding__definition_1abe27575e0f64d25b3920923743e17856"></a>

### `action`

```cpp
std::string atlas::ui_mvvm::action_binding_definition::action
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui_mvvm/include/atlas/ui_mvvm/action_handler.hpp#L14)

Named ViewModel action resolved once at setup.

<a name="structatlas_1_1ui__mvvm_1_1action__binding__definition_1a41487f5d15fa511fc4912e53ba5191dc"></a>

### `arguments`

```cpp
std::vector<mvvm::value> atlas::ui_mvvm::action_binding_definition::arguments {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui_mvvm/include/atlas/ui_mvvm/action_handler.hpp#L15)

Owned typed constant payload.

<a name="structatlas_1_1ui__mvvm_1_1action__binding__definition_1aeef3a7119f5f8079daa31c80c8eebf35"></a>

### `route`

```cpp
ui::route_phase atlas::ui_mvvm::action_binding_definition::route = ui::route_phase::target
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui_mvvm/include/atlas/ui_mvvm/action_handler.hpp#L16)

Explicit propagation stage.

<a name="structatlas_1_1ui__mvvm_1_1action__binding__definition_1adbc30e790ceb4ce74d77fc01b1d82a48"></a>

### `input_action`

```cpp
std::uint32_t atlas::ui_mvvm::action_binding_definition::input_action = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui_mvvm/include/atlas/ui_mvvm/action_handler.hpp#L17)

Required semantic input ID for event_kind::action.

<a name="structatlas_1_1ui__mvvm_1_1action__binding__definition_1a30837987180d454596b6fdf129bc1cfb"></a>

### `input_phase`

```cpp
input::action_phase atlas::ui_mvvm::action_binding_definition::input_phase =
input::action_phase::performed
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui_mvvm/include/atlas/ui_mvvm/action_handler.hpp#L18)

Semantic input phase filter.

