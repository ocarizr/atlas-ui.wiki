# atlas::mvvm

[Library index](library-mvvm)

[Source](https://github.com/ocarizr/atlas-ui/blob/f851d3ff3b46e6619001b4cf0945ef368be1c99c/libs/mvvm/include/atlas/mvvm/collection.hpp#L7)



- [atlas::mvvm::action_handle](api-mvvm-structatlas_1_1mvvm_1_1action__handle)

- [atlas::mvvm::collection_change](api-mvvm-structatlas_1_1mvvm_1_1collection__change)

- [atlas::mvvm::collection_definition](api-mvvm-structatlas_1_1mvvm_1_1collection__definition)

- [atlas::mvvm::collection_edit](api-mvvm-structatlas_1_1mvvm_1_1collection__edit)

- [atlas::mvvm::collection_handle](api-mvvm-structatlas_1_1mvvm_1_1collection__handle)

- [atlas::mvvm::collection_notification](api-mvvm-structatlas_1_1mvvm_1_1collection__notification)

- [atlas::mvvm::collection_view](api-mvvm-classatlas_1_1mvvm_1_1collection__view)

- [atlas::mvvm::command](api-mvvm-structatlas_1_1mvvm_1_1command)

- [atlas::mvvm::definition](api-mvvm-structatlas_1_1mvvm_1_1definition)

- [atlas::mvvm::event_handle](api-mvvm-structatlas_1_1mvvm_1_1event__handle)

- [atlas::mvvm::field_definition](api-mvvm-structatlas_1_1mvvm_1_1field__definition)

- [atlas::mvvm::field_handle](api-mvvm-structatlas_1_1mvvm_1_1field__handle)

- [atlas::mvvm::item_field_handle](api-mvvm-structatlas_1_1mvvm_1_1item__field__handle)

- [atlas::mvvm::item_handle](api-mvvm-structatlas_1_1mvvm_1_1item__handle)

- [atlas::mvvm::item_record](api-mvvm-structatlas_1_1mvvm_1_1item__record)

- [atlas::mvvm::notification](api-mvvm-structatlas_1_1mvvm_1_1notification)

- [atlas::mvvm::observer](api-mvvm-classatlas_1_1mvvm_1_1observer)

- [atlas::mvvm::parameter_definition](api-mvvm-structatlas_1_1mvvm_1_1parameter__definition)

- [atlas::mvvm::runtime_limits](api-mvvm-structatlas_1_1mvvm_1_1runtime__limits)

- [atlas::mvvm::schema](api-mvvm-classatlas_1_1mvvm_1_1schema)

- [atlas::mvvm::schema_limits](api-mvvm-structatlas_1_1mvvm_1_1schema__limits)

- [atlas::mvvm::signal_definition](api-mvvm-structatlas_1_1mvvm_1_1signal__definition)

- [atlas::mvvm::statistics](api-mvvm-structatlas_1_1mvvm_1_1statistics)

- [atlas::mvvm::subscription](api-mvvm-structatlas_1_1mvvm_1_1subscription)

- [atlas::mvvm::view_model](api-mvvm-classatlas_1_1mvvm_1_1view__model)

## Enum

<a name="collection_8hpp_1a646b5960fdfa25f560c0a218825119e6"></a>

### `collection_change_kind`

```cpp
collection_change_kind
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f851d3ff3b46e6619001b4cf0945ef368be1c99c/libs/mvvm/include/atlas/mvvm/collection.hpp#L52)

Ordered structural and typed item change events.

<a name="collection_8hpp_1a646b5960fdfa25f560c0a218825119e6a6907afc307dfd8d34e093bc14b8f3919"></a>

#### `inserted`

New generation at a validated position.

<a name="collection_8hpp_1a646b5960fdfa25f560c0a218825119e6ab07286ebbb5bc7aa91cc3eaa8bc19711"></a>

#### `removed`

Retired generation; before snapshot retains its values.

<a name="collection_8hpp_1a646b5960fdfa25f560c0a218825119e6a11dfd868d93bc2b0e4ce0bee5756f8b1"></a>

#### `moved`

Same generation at a different ordered position.

<a name="collection_8hpp_1a646b5960fdfa25f560c0a218825119e6a91bb248359043fe98416e259c9bdf10d"></a>

#### `replaced`

Complete record replacement preserves key and generation.

<a name="collection_8hpp_1a646b5960fdfa25f560c0a218825119e6aca6abd6d913dad9b8f79dfe645910dcc"></a>

#### `field_changed`

One typed field changed; equal writes are suppressed.

<a name="schema_8hpp_1ab0b3e749df493b7286142a3368260385"></a>

### `value_type`

```cpp
value_type
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f851d3ff3b46e6619001b4cf0945ef368be1c99c/libs/mvvm/include/atlas/mvvm/schema.hpp#L18)

Closed scalar vocabulary with explicit serialization and binding conversions.

<a name="schema_8hpp_1ab0b3e749df493b7286142a3368260385a84e2c64f38f78ba3ea5c905ab5a2da27"></a>

#### `boolean`

Logical value.

<a name="schema_8hpp_1ab0b3e749df493b7286142a3368260385a157db7df530023575515d366c9b672e8"></a>

#### `integer`

Signed 64-bit integer.

<a name="schema_8hpp_1ab0b3e749df493b7286142a3368260385ab1bc248a7ff2b2e95569f56de68615df"></a>

#### `number`

Finite IEEE double.

<a name="schema_8hpp_1ab0b3e749df493b7286142a3368260385a1cb251ec0d568de6a929b520c4aed8d1"></a>

#### `text`

Owned UTF-8 text.

<a name="view__model_8hpp_1a1ef54ebc583a06eef66b1937fac4e0d8"></a>

### `notification_kind`

```cpp
notification_kind
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f851d3ff3b46e6619001b4cf0945ef368be1c99c/libs/mvvm/include/atlas/mvvm/view_model.hpp#L10)

Notifications use independent action/event namespaces.

<a name="view__model_8hpp_1a1ef54ebc583a06eef66b1937fac4e0d8a8977dfac2f8e04cb96e66882235f5aba"></a>

#### `changed`

Distinct committed field value.

<a name="view__model_8hpp_1a1ef54ebc583a06eef66b1937fac4e0d8a418c5509e2171d55b0aee5c2ea4442b5"></a>

#### `action`

Invoked action, including repeated identical invocations.

<a name="view__model_8hpp_1a1ef54ebc583a06eef66b1937fac4e0d8a4119639092e62c55ea8be348e4d9260d"></a>

#### `event`

Explicit emitted event, including repeated identical emissions.

<a name="view__model_8hpp_1a1ef54ebc583a06eef66b1937fac4e0d8adb6d9b451b818ccc9a449383f2f0c450"></a>

#### `collection`

Atomic ordered collection transaction.

<a name="view__model_8hpp_1a31945b8463ad9532194072458064eba8"></a>

### `update_kind`

```cpp
update_kind
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f851d3ff3b46e6619001b4cf0945ef368be1c99c/libs/mvvm/include/atlas/mvvm/view_model.hpp#L30)

Unique serial mutation owner.

Atomic command batches keep relative updates distinct from absolute assignments.

<a name="view__model_8hpp_1a31945b8463ad9532194072458064eba8a4de8aa8803f1d41cf317eb0eadc2eb3c"></a>

#### `assign`

Absolute field value or ordered action/event invocation.

<a name="view__model_8hpp_1a31945b8463ad9532194072458064eba8affce7724c188ddfaad494b82865dacf2"></a>

#### `add_integer`

Checked integer delta.

<a name="view__model_8hpp_1a31945b8463ad9532194072458064eba8a07e0696df2f89a37cf02b6cd4409bb59"></a>

#### `add_number`

Checked finite numeric delta.

## Typedef

<a name="schema_8hpp_1a96ec02f0211ebc83220ec2ef5d3bb128"></a>

### `value`

```cpp
using atlas::mvvm::value = std::variant<bool, std::int64_t, double, std::string>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f851d3ff3b46e6619001b4cf0945ef368be1c99c/libs/mvvm/include/atlas/mvvm/schema.hpp#L25)

Owned boundary value.

## Func

<a name="schema_8hpp_1adb0f041a4e5ffff6ece90be64730dd42"></a>

### `invalid_text_byte`

```cpp
std::optional< std::size_t > atlas::mvvm::invalid_text_byte(std::string_view text) noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f851d3ff3b46e6619001b4cf0945ef368be1c99c/libs/mvvm/include/atlas/mvvm/schema.hpp#L27)

Locate the first malformed UTF-8 or XML-forbidden byte without allocating.

<a name="schema_8hpp_1abd21631cfcf5a2b16bda5463b73184bd"></a>

### `validate_text`

```cpp
void atlas::mvvm::validate_text(std::string_view text, std::size_t max_bytes)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f851d3ff3b46e6619001b4cf0945ef368be1c99c/libs/mvvm/include/atlas/mvvm/schema.hpp#L28)

Checked UTF-8/XML text.

<a name="schema_8hpp_1aa5f62233848fa97e1632094d7a2eab6f"></a>

### `type_of`

```cpp
value_type atlas::mvvm::type_of(const value &data) noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f851d3ff3b46e6619001b4cf0945ef368be1c99c/libs/mvvm/include/atlas/mvvm/schema.hpp#L29)

Stable variant-to-schema type mapping.

<a name="schema_8hpp_1ad9bbf0e2f3808a9f598ebad2d962d57a"></a>

### `compile`

```cpp
schema atlas::mvvm::compile(const definition &source, schema_limits limits={}, const diagnostics::services &destinations={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f851d3ff3b46e6619001b4cf0945ef368be1c99c/libs/mvvm/include/atlas/mvvm/schema.hpp#L165)

Copy and validate authored/generated definitions into immutable metadata.

Validate and copy editor/generated data into one immutable runtime schema.

