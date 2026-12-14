# atlas::input::context_definition

[Library index](library-input)

[Source](https://github.com/ocarizr/atlas-ui/blob/192db3dadfc62b69563d10d524f121241f141b8d/libs/input/include/atlas/input/input_system.hpp#L76)

Copied priority map configuration and its bindings.

## Public Attrib

<a name="structatlas_1_1input_1_1context__definition_1a796035b13c7f8a9a76c2732f1322447b"></a>

### `id`

```cpp
context_id atlas::input::context_definition::id
```

[Source](https://github.com/ocarizr/atlas-ui/blob/192db3dadfc62b69563d10d524f121241f141b8d/libs/input/include/atlas/input/input_system.hpp#L78)

Unique nonzero map identity.

<a name="structatlas_1_1input_1_1context__definition_1a343774e5fc46ad9a746578d70e087a0c"></a>

### `name`

```cpp
std::string_view atlas::input::context_definition::name
```

[Source](https://github.com/ocarizr/atlas-ui/blob/192db3dadfc62b69563d10d524f121241f141b8d/libs/input/include/atlas/input/input_system.hpp#L79)

Copied diagnostic name, at most 64 bytes.

<a name="structatlas_1_1input_1_1context__definition_1a9ce281c3c77040100276e8ec7b71aa44"></a>

### `priority`

```cpp
std::int32_t atlas::input::context_definition::priority = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/192db3dadfc62b69563d10d524f121241f141b8d/libs/input/include/atlas/input/input_system.hpp#L80)

Larger values win; equal priority uses smaller context ID.

<a name="structatlas_1_1input_1_1context__definition_1aafbb4494a08c196c4fb6bede57fce8cd"></a>

### `enabled`

```cpp
bool atlas::input::context_definition::enabled = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/192db3dadfc62b69563d10d524f121241f141b8d/libs/input/include/atlas/input/input_system.hpp#L81)

Initial activation request.

<a name="structatlas_1_1input_1_1context__definition_1a735422bc85a6827ba941091da9d57fb5"></a>

### `activation`

```cpp
activation_policy atlas::input::context_definition::activation = activation_policy::require_neutral
```

[Source](https://github.com/ocarizr/atlas-ui/blob/192db3dadfc62b69563d10d524f121241f141b8d/libs/input/include/atlas/input/input_system.hpp#L82)

Held-input policy.

<a name="structatlas_1_1input_1_1context__definition_1ad05fdcb562a14633eff826f93dce28df"></a>

### `bindings`

```cpp
std::span<const binding> atlas::input::context_definition::bindings {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/192db3dadfc62b69563d10d524f121241f141b8d/libs/input/include/atlas/input/input_system.hpp#L84)

Copied definitions; no borrowed configuration survives.

