# atlas::localization

[Library index](library-localization)

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/localization/include/atlas/localization/catalog.hpp#L13)



- [atlas::localization::context](api-localization-classatlas_1_1localization_1_1context)

- [atlas::localization::definition](api-localization-structatlas_1_1localization_1_1definition)

- [atlas::localization::language](api-localization-structatlas_1_1localization_1_1language)

- [atlas::localization::message](api-localization-structatlas_1_1localization_1_1message)

- [atlas::localization::message_key](api-localization-structatlas_1_1localization_1_1message__key)

- [atlas::localization::resolved_text](api-localization-structatlas_1_1localization_1_1resolved__text)

- [atlas::localization::subscription](api-localization-classatlas_1_1localization_1_1subscription)

## Enum

<a name="catalog_8hpp_1aafa1748579923b5601019cbf94ae6211"></a>

### `plural_category`

```cpp
plural_category
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/localization/include/atlas/localization/catalog.hpp#L16)

Unicode cardinal categories; these are not interchangeable across languages.

<a name="catalog_8hpp_1aafa1748579923b5601019cbf94ae6211ad02c4c4cde7ae76252540d116a40f23a"></a>

#### `zero`

Zero-specific form.

<a name="catalog_8hpp_1aafa1748579923b5601019cbf94ae6211af97c5d29941bfb1b2fdab0874906ab82"></a>

#### `one`

Singular-category form.

<a name="catalog_8hpp_1aafa1748579923b5601019cbf94ae6211ab8a9f715dbb64fd5c56e7783c6820a61"></a>

#### `two`

Dual-category form.

<a name="catalog_8hpp_1aafa1748579923b5601019cbf94ae6211a7c3daa31f887c333291d5cf04e541db5"></a>

#### `few`

Small-count category.

<a name="catalog_8hpp_1aafa1748579923b5601019cbf94ae6211a8cd283d8b7bacc277f2bae5e26ce6d1e"></a>

#### `many`

Large-count category.

<a name="catalog_8hpp_1aafa1748579923b5601019cbf94ae6211a795f3202b17cb6bc3d4b771d8c6c9eaf"></a>

#### `other`

Required general fallback form.

<a name="catalog_8hpp_1af19de08e52a6367348cc82285edd82b0"></a>

### `text_direction`

```cpp
text_direction
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/localization/include/atlas/localization/catalog.hpp#L26)

Base paragraph direction; mixed runs are shaped by the text backend.

<a name="catalog_8hpp_1af19de08e52a6367348cc82285edd82b0a1f8f6a66881ca551a945cf0ab4765dc1"></a>

#### `left_to_right`

Left-origin paragraph.

<a name="catalog_8hpp_1af19de08e52a6367348cc82285edd82b0a74ecbc5c277e2952aac1ac167699d74c"></a>

#### `right_to_left`

Right-origin paragraph.

## Typedef

<a name="catalog_8hpp_1a3cb29999c8fdbac12d00fed4730a0733"></a>

### `plural_selector`

```cpp
using atlas::localization::plural_selector = std::function<plural_category(std::string_view, double)>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/localization/include/atlas/localization/catalog.hpp#L66)

Injectable pure selector for another platform or deterministic tests.

## Func

<a name="catalog_8hpp_1af147fec6446442fac7f3e1b07880c894"></a>

### `normalize_tag`

```cpp
std::string atlas::localization::normalize_tag(std::string_view tag)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/localization/include/atlas/localization/catalog.hpp#L56)

Validate and canonicalize a bounded BCP-47-shaped tag; does not guess a locale.

<a name="catalog_8hpp_1a6f9f5e1e4f0f5871a6aa07b387697007"></a>

### `parse_xml`

```cpp
definition atlas::localization::parse_xml(std::string_view bytes, const diagnostics::services &sinks={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/localization/include/atlas/localization/catalog.hpp#L58)

Parse at most 8 MiB of XML bytes; never open a file or infer project paths.

<a name="catalog_8hpp_1a52237ca9c88686b7802f3792a37e979e"></a>

### `write_xml`

```cpp
std::string atlas::localization::write_xml(definition source)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/localization/include/atlas/localization/catalog.hpp#L60)

Validate and serialize an authored table without opening a file.

<a name="catalog_8hpp_1a934fa5f9bf8e445c19a75c3bc81c1125"></a>

### `select_plural`

```cpp
plural_category atlas::localization::select_plural(std::string_view locale, double number)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/localization/include/atlas/localization/catalog.hpp#L62)

Platform adapter for cardinal selection; throws when no backend is available.

<a name="catalog_8hpp_1ad41d5dadc5d98dbd1667e211bc518c7f"></a>

### `plural_backend_available`

```cpp
bool atlas::localization::plural_backend_available() noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/localization/include/atlas/localization/catalog.hpp#L64)

Query whether this build includes native cardinal selection.

