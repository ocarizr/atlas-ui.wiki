# atlas::mvvm::schema

[Library index](library-mvvm)

[Source](https://github.com/ocarizr/atlas-ui/blob/9325f2c0898d14a87f821e8d4812d736b5bb3118/libs/mvvm/include/atlas/mvvm/schema.hpp#L98)

Shareable immutable compiled metadata; name resolution is outside the update path.

## Friend

<a name="classatlas_1_1mvvm_1_1schema_1afee08ccbf6dda965bb9aab8205d5291e"></a>

### `detail::schema_builder`

```cpp
friend struct detail::schema_builder
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9325f2c0898d14a87f821e8d4812d736b5bb3118/libs/mvvm/include/atlas/mvvm/schema.hpp#L116)

Validated schema publication only.

## Public Func

<a name="classatlas_1_1mvvm_1_1schema_1abfddb053f7626e9ac43ceef565597230"></a>

### `schema`

```cpp
atlas::mvvm::schema::schema(const schema &)=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9325f2c0898d14a87f821e8d4812d736b5bb3118/libs/mvvm/include/atlas/mvvm/schema.hpp#L101)

Share immutable metadata, including rvalue arguments.

<a name="classatlas_1_1mvvm_1_1schema_1a9a0152a279accdd564c641d94ef786f2"></a>

### `operator=`

```cpp
schema & atlas::mvvm::schema::operator=(const schema &)=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9325f2c0898d14a87f821e8d4812d736b5bb3118/libs/mvvm/include/atlas/mvvm/schema.hpp#L102)

Retain validated identity through value copies.

<a name="classatlas_1_1mvvm_1_1schema_1a7458a5b57b735b809bb67e5257601c63"></a>

### `field`

```cpp
field_handle atlas::mvvm::schema::field(std::string_view name) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9325f2c0898d14a87f821e8d4812d736b5bb3118/libs/mvvm/include/atlas/mvvm/schema.hpp#L103)

Checked named field resolution.

<a name="classatlas_1_1mvvm_1_1schema_1afde4891c9b6f06103444ebfe1d782334"></a>

### `action`

```cpp
action_handle atlas::mvvm::schema::action(std::string_view name) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9325f2c0898d14a87f821e8d4812d736b5bb3118/libs/mvvm/include/atlas/mvvm/schema.hpp#L104)

Checked named action resolution.

<a name="classatlas_1_1mvvm_1_1schema_1a6be839326bbaa9acc821d18864715233"></a>

### `event`

```cpp
event_handle atlas::mvvm::schema::event(std::string_view name) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9325f2c0898d14a87f821e8d4812d736b5bb3118/libs/mvvm/include/atlas/mvvm/schema.hpp#L105)

Checked named event resolution.

<a name="classatlas_1_1mvvm_1_1schema_1a401505c59bdb5ccbbd0b59c808eebe44"></a>

### `validate`

```cpp
void atlas::mvvm::schema::validate(action_handle slot, std::span< const value > arguments) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9325f2c0898d14a87f821e8d4812d736b5bb3118/libs/mvvm/include/atlas/mvvm/schema.hpp#L107)

Validate an immutable action protocol.

<a name="classatlas_1_1mvvm_1_1schema_1a1f99db1170623439d46cc64f65dcdac0"></a>

### `validate`

```cpp
void atlas::mvvm::schema::validate(event_handle slot, std::span< const value > arguments) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9325f2c0898d14a87f821e8d4812d736b5bb3118/libs/mvvm/include/atlas/mvvm/schema.hpp#L110)

Validate an immutable event protocol.

<a name="classatlas_1_1mvvm_1_1schema_1aa6c6f67c330769241005de86c83a8c96"></a>

### `type`

```cpp
value_type atlas::mvvm::schema::type(field_handle slot) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9325f2c0898d14a87f821e8d4812d736b5bb3118/libs/mvvm/include/atlas/mvvm/schema.hpp#L112)

Reject foreign/stale/forged handles.

<a name="classatlas_1_1mvvm_1_1schema_1abf16523bf310abf84c36c2e71c43f6df"></a>

### `describe`

```cpp
const definition & atlas::mvvm::schema::describe() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9325f2c0898d14a87f821e8d4812d736b5bb3118/libs/mvvm/include/atlas/mvvm/schema.hpp#L113)

Borrow immutable authoring metadata.

<a name="classatlas_1_1mvvm_1_1schema_1a40418296921f3641e21c76f4b6d25204"></a>

### `identity`

```cpp
std::uint64_t atlas::mvvm::schema::identity() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9325f2c0898d14a87f821e8d4812d736b5bb3118/libs/mvvm/include/atlas/mvvm/schema.hpp#L114)

Process-local schema generation.

