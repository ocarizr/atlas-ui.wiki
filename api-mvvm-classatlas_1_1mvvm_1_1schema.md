# atlas::mvvm::schema

[Library index](library-mvvm)

[Source](https://github.com/ocarizr/atlas-ui/blob/55feba90698698f386e781d1de484023a2aa6a62/libs/mvvm/include/atlas/mvvm/schema.hpp#L132)

Shareable immutable compiled metadata; name resolution is outside the update path.

## Friend

<a name="classatlas_1_1mvvm_1_1schema_1afee08ccbf6dda965bb9aab8205d5291e"></a>

### `detail::schema_builder`

```cpp
friend struct detail::schema_builder
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55feba90698698f386e781d1de484023a2aa6a62/libs/mvvm/include/atlas/mvvm/schema.hpp#L155)

Validated schema publication only.

## Public Func

<a name="classatlas_1_1mvvm_1_1schema_1abfddb053f7626e9ac43ceef565597230"></a>

### `schema`

```cpp
atlas::mvvm::schema::schema(const schema &)=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55feba90698698f386e781d1de484023a2aa6a62/libs/mvvm/include/atlas/mvvm/schema.hpp#L135)

Share immutable metadata, including rvalue arguments.

<a name="classatlas_1_1mvvm_1_1schema_1a9a0152a279accdd564c641d94ef786f2"></a>

### `operator=`

```cpp
schema & atlas::mvvm::schema::operator=(const schema &)=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55feba90698698f386e781d1de484023a2aa6a62/libs/mvvm/include/atlas/mvvm/schema.hpp#L136)

Retain validated identity through value copies.

<a name="classatlas_1_1mvvm_1_1schema_1a383d1ff056f4f4c37a57afeade2ea6e5"></a>

### `collection`

```cpp
collection_handle atlas::mvvm::schema::collection(std::string_view name) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55feba90698698f386e781d1de484023a2aa6a62/libs/mvvm/include/atlas/mvvm/schema.hpp#L137)

Resolve collection once.

<a name="classatlas_1_1mvvm_1_1schema_1a15b7f57a1dbbfde32c1565b3c5634e57"></a>

### `item_field`

```cpp
item_field_handle atlas::mvvm::schema::item_field(collection_handle slot, std::string_view name) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55feba90698698f386e781d1de484023a2aa6a62/libs/mvvm/include/atlas/mvvm/schema.hpp#L138)

Resolve item field.

<a name="classatlas_1_1mvvm_1_1schema_1ace19fceddb0fa16a7df0d6fa9f1bc62d"></a>

### `describe`

```cpp
const collection_definition & atlas::mvvm::schema::describe(collection_handle slot) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55feba90698698f386e781d1de484023a2aa6a62/libs/mvvm/include/atlas/mvvm/schema.hpp#L140)

Validate collection.

<a name="classatlas_1_1mvvm_1_1schema_1a218d492aea1405b52b298387c946816b"></a>

### `item_type`

```cpp
value_type atlas::mvvm::schema::item_type(item_field_handle slot) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55feba90698698f386e781d1de484023a2aa6a62/libs/mvvm/include/atlas/mvvm/schema.hpp#L141)

Validate item field identity and type.

<a name="classatlas_1_1mvvm_1_1schema_1a7458a5b57b735b809bb67e5257601c63"></a>

### `field`

```cpp
field_handle atlas::mvvm::schema::field(std::string_view name) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55feba90698698f386e781d1de484023a2aa6a62/libs/mvvm/include/atlas/mvvm/schema.hpp#L142)

Checked named field resolution.

<a name="classatlas_1_1mvvm_1_1schema_1afde4891c9b6f06103444ebfe1d782334"></a>

### `action`

```cpp
action_handle atlas::mvvm::schema::action(std::string_view name) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55feba90698698f386e781d1de484023a2aa6a62/libs/mvvm/include/atlas/mvvm/schema.hpp#L143)

Checked named action resolution.

<a name="classatlas_1_1mvvm_1_1schema_1a6be839326bbaa9acc821d18864715233"></a>

### `event`

```cpp
event_handle atlas::mvvm::schema::event(std::string_view name) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55feba90698698f386e781d1de484023a2aa6a62/libs/mvvm/include/atlas/mvvm/schema.hpp#L144)

Checked named event resolution.

<a name="classatlas_1_1mvvm_1_1schema_1a401505c59bdb5ccbbd0b59c808eebe44"></a>

### `validate`

```cpp
void atlas::mvvm::schema::validate(action_handle slot, std::span< const value > arguments) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55feba90698698f386e781d1de484023a2aa6a62/libs/mvvm/include/atlas/mvvm/schema.hpp#L146)

Validate an immutable action protocol.

<a name="classatlas_1_1mvvm_1_1schema_1a1f99db1170623439d46cc64f65dcdac0"></a>

### `validate`

```cpp
void atlas::mvvm::schema::validate(event_handle slot, std::span< const value > arguments) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55feba90698698f386e781d1de484023a2aa6a62/libs/mvvm/include/atlas/mvvm/schema.hpp#L149)

Validate an immutable event protocol.

<a name="classatlas_1_1mvvm_1_1schema_1aa6c6f67c330769241005de86c83a8c96"></a>

### `type`

```cpp
value_type atlas::mvvm::schema::type(field_handle slot) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55feba90698698f386e781d1de484023a2aa6a62/libs/mvvm/include/atlas/mvvm/schema.hpp#L151)

Reject foreign/stale/forged handles.

<a name="classatlas_1_1mvvm_1_1schema_1abf16523bf310abf84c36c2e71c43f6df"></a>

### `describe`

```cpp
const definition & atlas::mvvm::schema::describe() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55feba90698698f386e781d1de484023a2aa6a62/libs/mvvm/include/atlas/mvvm/schema.hpp#L152)

Borrow immutable authoring metadata.

<a name="classatlas_1_1mvvm_1_1schema_1a40418296921f3641e21c76f4b6d25204"></a>

### `identity`

```cpp
std::uint64_t atlas::mvvm::schema::identity() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55feba90698698f386e781d1de484023a2aa6a62/libs/mvvm/include/atlas/mvvm/schema.hpp#L153)

Process-local schema generation.

