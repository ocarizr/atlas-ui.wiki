# atlas::scripting::callable_parameter

[Library index](library-scripting)

[Source](https://github.com/ocarizr/atlas-ui/blob/51074eaae36b7e9b61611f6d60c3ea86c685906d/libs/scripting/include/atlas/scripting/callables.hpp#L49)

Defaults may fill omitted trailing arguments; conversion is never implicit.

## Public Attrib

<a name="structatlas_1_1scripting_1_1callable__parameter_1a3675739e14e74d1fe3e0362cf4daeb1f"></a>

### `name`

```cpp
std::string atlas::scripting::callable_parameter::name
```

[Source](https://github.com/ocarizr/atlas-ui/blob/51074eaae36b7e9b61611f6d60c3ea86c685906d/libs/scripting/include/atlas/scripting/callables.hpp#L51)

Stable parameter name within a descriptor.

<a name="structatlas_1_1scripting_1_1callable__parameter_1a829ab0da03c6f0037cce01f5bcd59429"></a>

### `type`

```cpp
mvvm::value_type atlas::scripting::callable_parameter::type = mvvm::value_type::boolean
```

[Source](https://github.com/ocarizr/atlas-ui/blob/51074eaae36b7e9b61611f6d60c3ea86c685906d/libs/scripting/include/atlas/scripting/callables.hpp#L52)

Exact scalar protocol.

<a name="structatlas_1_1scripting_1_1callable__parameter_1aa2a9fea253296fa437aad649dd58b5c7"></a>

### `default_value`

```cpp
std::optional<mvvm::value> atlas::scripting::callable_parameter::default_value {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/51074eaae36b7e9b61611f6d60c3ea86c685906d/libs/scripting/include/atlas/scripting/callables.hpp#L53)

Omission requires an explicit default.

<a name="structatlas_1_1scripting_1_1callable__parameter_1ae249fb1fe9985b849496f2e438c0d2c2"></a>

### `choices`

```cpp
std::vector<callable_choice> atlas::scripting::callable_parameter::choices {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/51074eaae36b7e9b61611f6d60c3ea86c685906d/libs/scripting/include/atlas/scripting/callables.hpp#L54)

Integer-only optional inspector choices.

## Public Func

<a name="structatlas_1_1scripting_1_1callable__parameter_1a4da7d48f5b6d950bfec49b65a041a8d1"></a>

### `operator==`

```cpp
bool atlas::scripting::callable_parameter::operator==(const callable_parameter &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/51074eaae36b7e9b61611f6d60c3ea86c685906d/libs/scripting/include/atlas/scripting/callables.hpp#L55)

Reload schema comparison.

