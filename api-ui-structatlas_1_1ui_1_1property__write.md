# atlas::ui::property_write

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/c4e2ec55c67ceb116b1552be934c9016fe7577f3/libs/ui/include/atlas/ui/commands.hpp#L96)

One admitted absolute write; ordering follows serial production, never worker arrival.

## Public Attrib

<a name="structatlas_1_1ui_1_1property__write_1a9ebd21622514be767e00c6b117398d13"></a>

### `target`

```cpp
element_handle atlas::ui::property_write::target
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4e2ec55c67ceb116b1552be934c9016fe7577f3/libs/ui/include/atlas/ui/commands.hpp#L98)

Full identity, not an ECS pointer.

<a name="structatlas_1_1ui_1_1property__write_1aae6887003b3cfd2e7dece1d36504ddb9"></a>

### `field`

```cpp
property atlas::ui::property_write::field
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4e2ec55c67ceb116b1552be934c9016fe7577f3/libs/ui/include/atlas/ui/commands.hpp#L99)

Addressed built-in property.

<a name="structatlas_1_1ui_1_1property__write_1a821a3107de793fd3dd9ad44fce197820"></a>

### `value`

```cpp
property_value atlas::ui::property_write::value
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4e2ec55c67ceb116b1552be934c9016fe7577f3/libs/ui/include/atlas/ui/commands.hpp#L100)

Owned scalar value.

<a name="structatlas_1_1ui_1_1property__write_1a3d0fc2d53673eaf5477e2c546658370e"></a>

### `producer`

```cpp
std::uint64_t atlas::ui::property_write::producer = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4e2ec55c67ceb116b1552be934c9016fe7577f3/libs/ui/include/atlas/ui/commands.hpp#L101)

Nonzero stable identity assigned by the session.

<a name="structatlas_1_1ui_1_1property__write_1abfe04590c465c7e96b199fa456b61538"></a>

### `sequence`

```cpp
std::uint64_t atlas::ui::property_write::sequence = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4e2ec55c67ceb116b1552be934c9016fe7577f3/libs/ui/include/atlas/ui/commands.hpp#L102)

One-based admission order within this frame.

