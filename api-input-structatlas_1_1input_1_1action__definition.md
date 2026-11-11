# atlas::input::action_definition

[Library index](library-input)

[Source](https://github.com/ocarizr/atlas-ui/blob/1b7011df0ad2ff137ef1b194b4108bcd2998ec91/libs/input/include/atlas/input/input_system.hpp#L42)

Define between dispatch calls; definitions do not borrow name storage.

## Public Attrib

<a name="structatlas_1_1input_1_1action__definition_1a95480d0ac0e7111c3447b951709343dc"></a>

### `id`

```cpp
action_id atlas::input::action_definition::id
```

[Source](https://github.com/ocarizr/atlas-ui/blob/1b7011df0ad2ff137ef1b194b4108bcd2998ec91/libs/input/include/atlas/input/input_system.hpp#L44)

Unique nonzero action identity.

<a name="structatlas_1_1input_1_1action__definition_1ae1dbf4bf8224bf81ec502f29d634c85d"></a>

### `name`

```cpp
std::string_view atlas::input::action_definition::name
```

[Source](https://github.com/ocarizr/atlas-ui/blob/1b7011df0ad2ff137ef1b194b4108bcd2998ec91/libs/input/include/atlas/input/input_system.hpp#L45)

Copied diagnostic name, at most 64 bytes.

<a name="structatlas_1_1input_1_1action__definition_1af44eadc639d76b712938e533b3720628"></a>

### `type`

```cpp
value_type atlas::input::action_definition::type = value_type::button
```

[Source](https://github.com/ocarizr/atlas-ui/blob/1b7011df0ad2ff137ef1b194b4108bcd2998ec91/libs/input/include/atlas/input/input_system.hpp#L46)

Declared semantic shape.

<a name="structatlas_1_1input_1_1action__definition_1ae3d34c4f4433a68ae6281824c2b915c4"></a>

### `modifier`

```cpp
std::shared_ptr<const value_modifier> atlas::input::action_definition::modifier {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/1b7011df0ad2ff137ef1b194b4108bcd2998ec91/libs/input/include/atlas/input/input_system.hpp#L47)

Optional post-aggregation transformation.

<a name="structatlas_1_1input_1_1action__definition_1a1d58c4f448719996f0e77652e4f1605f"></a>

### `trigger`

```cpp
std::shared_ptr<const input_trigger> atlas::input::action_definition::trigger {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/1b7011df0ad2ff137ef1b194b4108bcd2998ec91/libs/input/include/atlas/input/input_system.hpp#L48)

Null selects ordinary press/value behavior.

