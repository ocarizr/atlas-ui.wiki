# atlas::mvvm::collection_change

[Library index](library-mvvm)

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/mvvm/include/atlas/mvvm/collection.hpp#L80)

Positions refer to the working state immediately before/after each ordered edit.

## Public Attrib

<a name="structatlas_1_1mvvm_1_1collection__change_1a2bcc4dfb8e999cb956014cbe3f9397f4"></a>

### `kind`

```cpp
collection_change_kind atlas::mvvm::collection_change::kind
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/mvvm/include/atlas/mvvm/collection.hpp#L82)

Structural or typed event.

<a name="structatlas_1_1mvvm_1_1collection__change_1a054b73efded7bfa0659f85dc42ec7893"></a>

### `item`

```cpp
item_handle atlas::mvvm::collection_change::item
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/mvvm/include/atlas/mvvm/collection.hpp#L83)

Affected stable identity.

<a name="structatlas_1_1mvvm_1_1collection__change_1a2a3841814f647c95cacae6eac191c305"></a>

### `before`

```cpp
std::size_t atlas::mvvm::collection_change::before
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/mvvm/include/atlas/mvvm/collection.hpp#L84)

Previous position; size_t max for insertion.

<a name="structatlas_1_1mvvm_1_1collection__change_1ab72372f27fba9cf4d14238208835eca5"></a>

### `after`

```cpp
std::size_t atlas::mvvm::collection_change::after
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/mvvm/include/atlas/mvvm/collection.hpp#L85)

Resulting position; size_t max for removal.

<a name="structatlas_1_1mvvm_1_1collection__change_1a2362ca3f1044743a32e4c4f2d0dd0b71"></a>

### `field`

```cpp
item_field_handle atlas::mvvm::collection_change::field {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/mvvm/include/atlas/mvvm/collection.hpp#L86)

Valid only for field_changed.

