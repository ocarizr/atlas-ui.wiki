# atlas::ui_content::item_property_binding

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/ui_content/include/atlas/ui_content/generation_document.hpp#L27)

One root or descendant property compiled against its entry's immutable capture.

## Public Attrib

<a name="structatlas_1_1ui__content_1_1item__property__binding_1a75c9ce1f8da71384a81ac71a61c1a152"></a>

### `context`

```cpp
std::string atlas::ui_content::item_property_binding::context
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/ui_content/include/atlas/ui_content/generation_document.hpp#L29)

Widget-local item context, never a scalar model name.

<a name="structatlas_1_1ui__content_1_1item__property__binding_1a71722cf4ac22214d0afd53decd991b52"></a>

### `binding`

```cpp
ui_mvvm::binding_definition atlas::ui_content::item_property_binding::binding
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/ui_content/include/atlas/ui_content/generation_document.hpp#L30)

Typed field, property and explicit direction.

<a name="structatlas_1_1ui__content_1_1item__property__binding_1ad867c8fbc677153f503eb93631f31656"></a>

### `absent`

```cpp
mvvm::value atlas::ui_content::item_property_binding::absent = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/ui_content/include/atlas/ui_content/generation_document.hpp#L31)

Explicit absence presentation, validated against the contract.

<a name="structatlas_1_1ui__content_1_1item__property__binding_1a2b91fdbd0f2c93f129916e018b618b38"></a>

### `presence`

```cpp
bool atlas::ui_content::item_property_binding::presence = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/ui_content/include/atlas/ui_content/generation_document.hpp#L32)

Bind record presence instead of reading an item field.

