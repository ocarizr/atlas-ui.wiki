# atlas::localization

[Library index](library-localization)

[Source](https://github.com/ocarizr/atlas-ui/blob/f851d3ff3b46e6619001b4cf0945ef368be1c99c/libs/localization/include/atlas/localization/catalog.hpp#L11)



- [atlas::localization::catalog_error](api-localization-structatlas_1_1localization_1_1catalog__error)

- [atlas::localization::context](api-localization-classatlas_1_1localization_1_1context)

- [atlas::localization::definition](api-localization-structatlas_1_1localization_1_1definition)

- [atlas::localization::language](api-localization-structatlas_1_1localization_1_1language)

- [atlas::localization::message](api-localization-structatlas_1_1localization_1_1message)

- [atlas::localization::message_key](api-localization-structatlas_1_1localization_1_1message__key)

- [atlas::localization::resolved_text](api-localization-structatlas_1_1localization_1_1resolved__text)

- [atlas::localization::subscription](api-localization-classatlas_1_1localization_1_1subscription)

- [atlas::localization::validation_slot](api-localization-structatlas_1_1localization_1_1validation__slot)

## Enum

<a name="definition_8hpp_1aafa1748579923b5601019cbf94ae6211"></a>

### `plural_category`

```cpp
plural_category
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f851d3ff3b46e6619001b4cf0945ef368be1c99c/libs/localization/include/atlas/localization/definition.hpp#L15)

Unicode cardinal categories; these are not interchangeable across languages.

<a name="definition_8hpp_1aafa1748579923b5601019cbf94ae6211ad02c4c4cde7ae76252540d116a40f23a"></a>

#### `zero`

Zero-specific form.

<a name="definition_8hpp_1aafa1748579923b5601019cbf94ae6211af97c5d29941bfb1b2fdab0874906ab82"></a>

#### `one`

Singular-category form.

<a name="definition_8hpp_1aafa1748579923b5601019cbf94ae6211ab8a9f715dbb64fd5c56e7783c6820a61"></a>

#### `two`

Dual-category form.

<a name="definition_8hpp_1aafa1748579923b5601019cbf94ae6211a7c3daa31f887c333291d5cf04e541db5"></a>

#### `few`

Small-count category.

<a name="definition_8hpp_1aafa1748579923b5601019cbf94ae6211a8cd283d8b7bacc277f2bae5e26ce6d1e"></a>

#### `many`

Large-count category.

<a name="definition_8hpp_1aafa1748579923b5601019cbf94ae6211a795f3202b17cb6bc3d4b771d8c6c9eaf"></a>

#### `other`

Required general fallback form.

<a name="definition_8hpp_1af19de08e52a6367348cc82285edd82b0"></a>

### `text_direction`

```cpp
text_direction
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f851d3ff3b46e6619001b4cf0945ef368be1c99c/libs/localization/include/atlas/localization/definition.hpp#L25)

Base paragraph direction; mixed runs are shaped by the text backend.

<a name="definition_8hpp_1af19de08e52a6367348cc82285edd82b0a1f8f6a66881ca551a945cf0ab4765dc1"></a>

#### `left_to_right`

Left-origin paragraph.

<a name="definition_8hpp_1af19de08e52a6367348cc82285edd82b0a74ecbc5c277e2952aac1ac167699d74c"></a>

#### `right_to_left`

Right-origin paragraph.

<a name="validation_8hpp_1a7ab9d7fe24551fe60b3a8b9b4d964802"></a>

### `catalog_errc`

```cpp
catalog_errc
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f851d3ff3b46e6619001b4cf0945ef368be1c99c/libs/localization/include/atlas/localization/validation.hpp#L14)

Stable domain codes, independent of presentation and exception types.

<a name="validation_8hpp_1a7ab9d7fe24551fe60b3a8b9b4d964802a77580a0aa6ef6c2cc10db180525a63ea"></a>

#### `language_count`

Empty or oversized catalog.

<a name="validation_8hpp_1a7ab9d7fe24551fe60b3a8b9b4d964802af6225a044032d6586386bdcc41352255"></a>

#### `tag_length`

Tag outside the byte bounds.

<a name="validation_8hpp_1a7ab9d7fe24551fe60b3a8b9b4d964802a8bf486ea04d33f68cc995e8a41f0b082"></a>

#### `invalid_subtag`

Invalid character or segment length.

<a name="validation_8hpp_1a7ab9d7fe24551fe60b3a8b9b4d964802a099373b434dde9796d0bb977010b597b"></a>

#### `empty_subtag`

Missing final segment.

<a name="validation_8hpp_1a7ab9d7fe24551fe60b3a8b9b4d964802aac0060b8a76b274e8757a21823d25489"></a>

#### `duplicate_language`

Repeated normalized tag.

<a name="validation_8hpp_1a7ab9d7fe24551fe60b3a8b9b4d964802a3f92595f912aaf15b68993883eab17bc"></a>

#### `message_count`

Table exceeds the message limit.

<a name="validation_8hpp_1a7ab9d7fe24551fe60b3a8b9b4d964802a29918a9b9f29862c4b23976b57ec4b01"></a>

#### `invalid_direction`

Unknown paragraph direction.

<a name="validation_8hpp_1a7ab9d7fe24551fe60b3a8b9b4d964802af6821fa36d2b263725a3de63cbebb5a0"></a>

#### `missing_fallback`

No matching table.

<a name="validation_8hpp_1a7ab9d7fe24551fe60b3a8b9b4d964802a46d931ec9ec713926b18eac559d259cc"></a>

#### `insufficient_space`

Retry with required_slots.

<a name="validation_8hpp_1a7ab9d7fe24551fe60b3a8b9b4d964802a08ba7680bdc2af907c05c768e556eeed"></a>

#### `text_limit`

Field exceeds its byte limit.

<a name="validation_8hpp_1a7ab9d7fe24551fe60b3a8b9b4d964802ab21de7b2b989cd74afd4fb49105320fb"></a>

#### `invalid_utf8`

Invalid leading byte or NUL.

<a name="validation_8hpp_1a7ab9d7fe24551fe60b3a8b9b4d964802af21856685a14af2dd5c19f83b16e1b14"></a>

#### `truncated_utf8`

Incomplete sequence.

<a name="validation_8hpp_1a7ab9d7fe24551fe60b3a8b9b4d964802ae6563cbada6b108ae010ef144ae34033"></a>

#### `invalid_continuation`

Invalid continuation byte.

<a name="validation_8hpp_1a7ab9d7fe24551fe60b3a8b9b4d964802a66ca57e2b64df877e64422c58e694bf3"></a>

#### `invalid_scalar`

Overlong, surrogate or out-of-range scalar.

<a name="validation_8hpp_1a7ab9d7fe24551fe60b3a8b9b4d964802ab0f9bf7a9116db08f471bf8fc5eaffdb"></a>

#### `empty_key`

Key has no bytes.

<a name="validation_8hpp_1a7ab9d7fe24551fe60b3a8b9b4d964802a5d0b1fc04a0db33171e03814f422466c"></a>

#### `invalid_message`

Literal or plural invariant violated.

<a name="validation_8hpp_1a7ab9d7fe24551fe60b3a8b9b4d964802a839571e694730cc9dba37a5e0c483150"></a>

#### `decoded_limit`

Aggregate byte budget exceeded.

<a name="validation_8hpp_1a7ab9d7fe24551fe60b3a8b9b4d964802a69ffd44890319f0c7825cafb682a0480"></a>

#### `duplicate_key`

Repeated key in one language.

<a name="validation_8hpp_1a7ab9d7fe24551fe60b3a8b9b4d964802af1ffe00a805e215efc3661c749799bd5"></a>

#### `unknown_key`

Translation outside the fallback schema.

<a name="validation_8hpp_1a83383fb31caab06d7a70cb1f6e9aa5bf"></a>

### `catalog_operation`

```cpp
catalog_operation
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f851d3ff3b46e6619001b4cf0945ef368be1c99c/libs/localization/include/atlas/localization/validation.hpp#L38)

Validation step that rejected the input.

<a name="validation_8hpp_1a83383fb31caab06d7a70cb1f6e9aa5bfa46f22f2a56ddd091f4b2b2c35c5ca989"></a>

#### `catalog`

Table admission.

<a name="validation_8hpp_1a83383fb31caab06d7a70cb1f6e9aa5bfa4ccb1142ebdd7ca505d88c28df648283"></a>

#### `fallback`

Fallback tag or selection.

<a name="validation_8hpp_1a83383fb31caab06d7a70cb1f6e9aa5bfa8512ae7d57b1396273f76fe6ed341a23"></a>

#### `language`

Table metadata.

<a name="validation_8hpp_1a83383fb31caab06d7a70cb1f6e9aa5bfac9550d5fad73447fc24ba47f95d1c6b7"></a>

#### `schema`

Fallback index or key membership.

<a name="validation_8hpp_1a83383fb31caab06d7a70cb1f6e9aa5bfa78e731027d8fd50ed642340b7c9a63b3"></a>

#### `message`

Message invariants.

<a name="validation_8hpp_1a83383fb31caab06d7a70cb1f6e9aa5bfa3c6e0b8a9c15224a8228b9a98ca1531d"></a>

#### `key`

Key bytes.

<a name="validation_8hpp_1a83383fb31caab06d7a70cb1f6e9aa5bfaf0d674f1e0ed4292267f149c5983db02"></a>

#### `literal`

Literal bytes.

<a name="validation_8hpp_1a83383fb31caab06d7a70cb1f6e9aa5bfa3fcdb73d36d54f2cc22d0f68e6b6e182"></a>

#### `form`

Plural form bytes.

## Typedef

<a name="catalog_8hpp_1a3cb29999c8fdbac12d00fed4730a0733"></a>

### `plural_selector`

```cpp
using atlas::localization::plural_selector = std::function<plural_category(std::string_view, double)>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f851d3ff3b46e6619001b4cf0945ef368be1c99c/libs/localization/include/atlas/localization/catalog.hpp#L24)

Injectable pure selector for another platform or deterministic tests.

<a name="validation_8hpp_1a0f46f2cd8e560db36475dafd8ec10c79"></a>

### `validation_result`

```cpp
using atlas::localization::validation_result = result<void, catalog_error>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f851d3ff3b46e6619001b4cf0945ef368be1c99c/libs/localization/include/atlas/localization/validation.hpp#L71)

A completed check or a self-contained domain error.

## Func

<a name="catalog_8hpp_1af147fec6446442fac7f3e1b07880c894"></a>

### `normalize_tag`

```cpp
std::string atlas::localization::normalize_tag(std::string_view tag)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f851d3ff3b46e6619001b4cf0945ef368be1c99c/libs/localization/include/atlas/localization/catalog.hpp#L14)

Validate and canonicalize a bounded BCP-47-shaped tag; does not guess a locale.

<a name="catalog_8hpp_1a6f9f5e1e4f0f5871a6aa07b387697007"></a>

### `parse_xml`

```cpp
definition atlas::localization::parse_xml(std::string_view bytes, const diagnostics::services &sinks={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f851d3ff3b46e6619001b4cf0945ef368be1c99c/libs/localization/include/atlas/localization/catalog.hpp#L16)

Parse at most 8 MiB of XML bytes; never open a file or infer project paths.

<a name="catalog_8hpp_1a52237ca9c88686b7802f3792a37e979e"></a>

### `write_xml`

```cpp
std::string atlas::localization::write_xml(definition source)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f851d3ff3b46e6619001b4cf0945ef368be1c99c/libs/localization/include/atlas/localization/catalog.hpp#L18)

Validate and serialize an authored table without opening a file.

<a name="catalog_8hpp_1a934fa5f9bf8e445c19a75c3bc81c1125"></a>

### `select_plural`

```cpp
plural_category atlas::localization::select_plural(std::string_view locale, double number)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f851d3ff3b46e6619001b4cf0945ef368be1c99c/libs/localization/include/atlas/localization/catalog.hpp#L20)

Platform adapter for cardinal selection; throws when no backend is available.

<a name="catalog_8hpp_1ad41d5dadc5d98dbd1667e211bc518c7f"></a>

### `plural_backend_available`

```cpp
bool atlas::localization::plural_backend_available() noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f851d3ff3b46e6619001b4cf0945ef368be1c99c/libs/localization/include/atlas/localization/catalog.hpp#L22)

Query whether this build includes native cardinal selection.

<a name="validation_8hpp_1af39a6dea5c7b2eb983e59f37402682eb"></a>

### `validate_catalog`

```cpp
validation_result atlas::localization::validate_catalog(const definition &source, std::span< validation_slot > scratch) noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f851d3ff3b46e6619001b4cf0945ef368be1c99c/libs/localization/include/atlas/localization/validation.hpp#L75)

Check without allocating, normalizing in place, or publishing. Scratch may be overwritten.

