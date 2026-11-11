# atlas::ui_content::instance

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a6fad612004ba7d61c4d8ed71319990957bb25/libs/ui_content/include/atlas/ui_content/instance.hpp#L39)

Own a tree, input routes, property subscriptions and one shared Lua domain.

## Public Static Func

<a name="classatlas_1_1ui__content_1_1instance_1a41855559da80b5878ed05d3b9dbe9de7"></a>

### `build`

```cpp
static std::unique_ptr< instance > atlas::ui_content::instance::build(const document &source, const construction &options)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a6fad612004ba7d61c4d8ed71319990957bb25/libs/ui_content/include/atlas/ui_content/instance.hpp#L43)

Construct a private candidate; failure leaves any previous instance intact.

## Public Func

<a name="classatlas_1_1ui__content_1_1instance_1a86f91b1f5ae09240e855862c0e54249d"></a>

### `~instance`

```cpp
atlas::ui_content::instance::~instance()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a6fad612004ba7d61c4d8ed71319990957bb25/libs/ui_content/include/atlas/ui_content/instance.hpp#L45)

Retire all registrations on the owner without invoking callbacks.

<a name="classatlas_1_1ui__content_1_1instance_1a9aad2cea523d1c0fa74836728a22b008"></a>

### `instance`

```cpp
atlas::ui_content::instance::instance(const instance &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a6fad612004ba7d61c4d8ed71319990957bb25/libs/ui_content/include/atlas/ui_content/instance.hpp#L46)

A mutable composition has one owner.

<a name="classatlas_1_1ui__content_1_1instance_1a7a2f365be6ecc4bbb3fdb015183a2e09"></a>

### `operator=`

```cpp
instance & atlas::ui_content::instance::operator=(const instance &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a6fad612004ba7d61c4d8ed71319990957bb25/libs/ui_content/include/atlas/ui_content/instance.hpp#L47)

A mutable composition has one owner.

<a name="classatlas_1_1ui__content_1_1instance_1a34dabba9b1f178ae9be8c602880ca4de"></a>

### `find`

```cpp
ui::element_handle atlas::ui_content::instance::find(std::string_view id) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a6fad612004ba7d61c4d8ed71319990957bb25/libs/ui_content/include/atlas/ui_content/instance.hpp#L50)

Resolve a live authored ID.

<a name="classatlas_1_1ui__content_1_1instance_1a777b4b70191f0d3a32e0ae24a737c029"></a>

### `texture`

```cpp
std::optional< assets::asset_ref > atlas::ui_content::instance::texture(std::string_view id) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a6fad612004ba7d61c4d8ed71319990957bb25/libs/ui_content/include/atlas/ui_content/instance.hpp#L52)

Image ref.

<a name="classatlas_1_1ui__content_1_1instance_1ab573ead10aafad833b617ead56d51423"></a>

### `model`

```cpp
mvvm::view_model & atlas::ui_content::instance::model(std::string_view context)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a6fad612004ba7d61c4d8ed71319990957bb25/libs/ui_content/include/atlas/ui_content/instance.hpp#L53)

Borrow a live model.

<a name="classatlas_1_1ui__content_1_1instance_1ae33d3a02b39b8413c308d4ed95fb8d5d"></a>

### `tree`

```cpp
ui::element_tree & atlas::ui_content::instance::tree()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a6fad612004ba7d61c4d8ed71319990957bb25/libs/ui_content/include/atlas/ui_content/instance.hpp#L54)

Borrow owner-affine UI state.

<a name="classatlas_1_1ui__content_1_1instance_1ab76217aa51490966565fa6859aa7cd0f"></a>

### `input`

```cpp
ui::input_session & atlas::ui_content::instance::input()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a6fad612004ba7d61c4d8ed71319990957bb25/libs/ui_content/include/atlas/ui_content/instance.hpp#L55)

Borrow owner-affine routing.

<a name="classatlas_1_1ui__content_1_1instance_1a63fbfc968b224e676e28a5f232b9a739"></a>

### `scripts`

```cpp
scripting::domain & atlas::ui_content::instance::scripts()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a6fad612004ba7d61c4d8ed71319990957bb25/libs/ui_content/include/atlas/ui_content/instance.hpp#L56)

Borrow the single UI domain.

<a name="classatlas_1_1ui__content_1_1instance_1a80081c6ee11712fde3dc14421192bb0b"></a>

### `begin_models`

```cpp
void atlas::ui_content::instance::begin_models(std::uint64_t frame)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a6fad612004ba7d61c4d8ed71319990957bb25/libs/ui_content/include/atlas/ui_content/instance.hpp#L57)

Begin matching model and Lua frames before input.

<a name="classatlas_1_1ui__content_1_1instance_1aadf9c98699d5a26c3f0e7b3e73180baf"></a>

### `synchronize`

```cpp
void atlas::ui_content::instance::synchronize()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a6fad612004ba7d61c4d8ed71319990957bb25/libs/ui_content/include/atlas/ui_content/instance.hpp#L58)

Flush models, apply Lua subscription edits and queue property writes.

<a name="classatlas_1_1ui__content_1_1instance_1a2265c009217ca4789a00f1c04d442d2a"></a>

### `write_back`

```cpp
void atlas::ui_content::instance::write_back(std::string_view id, ui::property property, ui::property_value value)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a6fad612004ba7d61c4d8ed71319990957bb25/libs/ui_content/include/atlas/ui_content/instance.hpp#L60)

Queue the explicit reverse write for an authored two-way binding.

