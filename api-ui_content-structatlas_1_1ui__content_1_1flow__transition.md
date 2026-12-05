# atlas::ui_content::flow_transition

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/5088eba6ce7e46bc182766ef033cd6c0fc92f5d7/libs/ui_content/include/atlas/ui_content/flow.hpp#L67)

Declaration order breaks ties between bindings on one control.

## Public Attrib

<a name="structatlas_1_1ui__content_1_1flow__transition_1ac1d4f3cfb05d00f4764b7926f0f81c03"></a>

### `id`

```cpp
std::string atlas::ui_content::flow_transition::id
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5088eba6ce7e46bc182766ef033cd6c0fc92f5d7/libs/ui_content/include/atlas/ui_content/flow.hpp#L69)

Stable action name.

<a name="structatlas_1_1ui__content_1_1flow__transition_1a4a7503dd2fd3ad5874e2da2b2d97aa13"></a>

### `from`

```cpp
std::string atlas::ui_content::flow_transition::from
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5088eba6ce7e46bc182766ef033cd6c0fc92f5d7/libs/ui_content/include/atlas/ui_content/flow.hpp#L70)

The screen that must own input in its region.

<a name="structatlas_1_1ui__content_1_1flow__transition_1a998151538f9dc5ac66da7b56371f85f6"></a>

### `to`

```cpp
std::string atlas::ui_content::flow_transition::to {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5088eba6ce7e46bc182766ef033cd6c0fc92f5d7/libs/ui_content/include/atlas/ui_content/flow.hpp#L71)

Same-region destination for push/replace/overlay.

<a name="structatlas_1_1ui__content_1_1flow__transition_1a238e5ec6073fd37db2f9bb18a045c2dd"></a>

### `operation`

```cpp
flow_operation atlas::ui_content::flow_transition::operation = flow_operation::push
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5088eba6ce7e46bc182766ef033cd6c0fc92f5d7/libs/ui_content/include/atlas/ui_content/flow.hpp#L72)

History operation.

<a name="structatlas_1_1ui__content_1_1flow__transition_1a7186aa5e0e95608f09ebbb3fbc7b3b1a"></a>

### `guard`

```cpp
std::optional<flow_guard> atlas::ui_content::flow_transition::guard {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5088eba6ce7e46bc182766ef033cd6c0fc92f5d7/libs/ui_content/include/atlas/ui_content/flow.hpp#L73)

Optional typed gate.

<a name="structatlas_1_1ui__content_1_1flow__transition_1a10e915a9a6f2fda9e7800f04ec8d3cca"></a>

### `enabled`

```cpp
bool atlas::ui_content::flow_transition::enabled = true
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5088eba6ce7e46bc182766ef033cd6c0fc92f5d7/libs/ui_content/include/atlas/ui_content/flow.hpp#L74)

Disabled actions stay authored but do not execute.

<a name="structatlas_1_1ui__content_1_1flow__transition_1a5107317eedbded07e82aab73e13c1e5c"></a>

### `control`

```cpp
std::string atlas::ui_content::flow_transition::control {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5088eba6ce7e46bc182766ef033cd6c0fc92f5d7/libs/ui_content/include/atlas/ui_content/flow.hpp#L75)

Optional authored element on the source screen.

<a name="structatlas_1_1ui__content_1_1flow__transition_1a649fc926aef68e432f65f97189cf443b"></a>

### `action`

```cpp
std::uint32_t atlas::ui_content::flow_transition::action {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5088eba6ce7e46bc182766ef033cd6c0fc92f5d7/libs/ui_content/include/atlas/ui_content/flow.hpp#L76)

Zero means pointer-up; otherwise a performed semantic action.

