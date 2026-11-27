# atlas::mvvm

[Library index](library-mvvm)

[Source](https://github.com/ocarizr/atlas-ui/blob/097bdf08a9d9c14dd654699d4a710763f276b5e6/libs/mvvm/include/atlas/mvvm/schema.hpp#L14)



- [atlas::mvvm::action_handle](api-mvvm-structatlas_1_1mvvm_1_1action__handle)

- [atlas::mvvm::command](api-mvvm-structatlas_1_1mvvm_1_1command)

- [atlas::mvvm::definition](api-mvvm-structatlas_1_1mvvm_1_1definition)

- [atlas::mvvm::event_handle](api-mvvm-structatlas_1_1mvvm_1_1event__handle)

- [atlas::mvvm::field_definition](api-mvvm-structatlas_1_1mvvm_1_1field__definition)

- [atlas::mvvm::field_handle](api-mvvm-structatlas_1_1mvvm_1_1field__handle)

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

<a name="schema_8hpp_1ab0b3e749df493b7286142a3368260385"></a>

### `value_type`

```cpp
value_type
```

[Source](https://github.com/ocarizr/atlas-ui/blob/097bdf08a9d9c14dd654699d4a710763f276b5e6/libs/mvvm/include/atlas/mvvm/schema.hpp#L17)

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

[Source](https://github.com/ocarizr/atlas-ui/blob/097bdf08a9d9c14dd654699d4a710763f276b5e6/libs/mvvm/include/atlas/mvvm/view_model.hpp#L10)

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

<a name="view__model_8hpp_1a31945b8463ad9532194072458064eba8"></a>

### `update_kind`

```cpp
update_kind
```

[Source](https://github.com/ocarizr/atlas-ui/blob/097bdf08a9d9c14dd654699d4a710763f276b5e6/libs/mvvm/include/atlas/mvvm/view_model.hpp#L28)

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

[Source](https://github.com/ocarizr/atlas-ui/blob/097bdf08a9d9c14dd654699d4a710763f276b5e6/libs/mvvm/include/atlas/mvvm/schema.hpp#L24)

Owned boundary value.

## Func

<a name="schema_8hpp_1abd21631cfcf5a2b16bda5463b73184bd"></a>

### `validate_text`

```cpp
void atlas::mvvm::validate_text(std::string_view text, std::size_t max_bytes)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/097bdf08a9d9c14dd654699d4a710763f276b5e6/libs/mvvm/include/atlas/mvvm/schema.hpp#L25)

Checked UTF-8/XML text.

<a name="schema_8hpp_1aa5f62233848fa97e1632094d7a2eab6f"></a>

### `type_of`

```cpp
value_type atlas::mvvm::type_of(const value &data) noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/097bdf08a9d9c14dd654699d4a710763f276b5e6/libs/mvvm/include/atlas/mvvm/schema.hpp#L26)

Stable variant-to-schema type mapping.

<a name="schema_8hpp_1ad9bbf0e2f3808a9f598ebad2d962d57a"></a>

### `compile`

```cpp
schema atlas::mvvm::compile(const definition &source, schema_limits limits={}, const diagnostics::services &destinations={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/097bdf08a9d9c14dd654699d4a710763f276b5e6/libs/mvvm/include/atlas/mvvm/schema.hpp#L123)

Copy and validate authored/generated definitions into immutable metadata.

Validate and copy editor/generated data into one immutable runtime schema.

