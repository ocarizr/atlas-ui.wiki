# atlas::ui_content::event_action

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/e645b366565e5da2d874fe644269752527de69f0/libs/ui_content/include/atlas/ui_content/document.hpp#L44)

Stable event/action data owned by the UI asset, resolved by its Flow host.

## Public Attrib

<a name="structatlas_1_1ui__content_1_1event__action_1ae091af209d443996d2a8cdd312c20a32"></a>

### `event`

```cpp
authored_event atlas::ui_content::event_action::event = authored_event::click
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e645b366565e5da2d874fe644269752527de69f0/libs/ui_content/include/atlas/ui_content/document.hpp#L46)

Supported semantic control event.

<a name="structatlas_1_1ui__content_1_1event__action_1a3620ce9d2551dc9331a26c93c88448ee"></a>

### `action`

```cpp
std::string atlas::ui_content::event_action::action
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e645b366565e5da2d874fe644269752527de69f0/libs/ui_content/include/atlas/ui_content/document.hpp#L47)

Built-in atlas action or registered native/Lua descriptor ID.

<a name="structatlas_1_1ui__content_1_1event__action_1a130a2859fdf33b608bdc27a862611081"></a>

### `context`

```cpp
std::string atlas::ui_content::event_action::context {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e645b366565e5da2d874fe644269752527de69f0/libs/ui_content/include/atlas/ui_content/document.hpp#L48)

Named ViewModel context for a registered action.

<a name="structatlas_1_1ui__content_1_1event__action_1a1cb5c40f0c5fdc28f9f794d3b2dab040"></a>

### `screen`

```cpp
std::string atlas::ui_content::event_action::screen {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e645b366565e5da2d874fe644269752527de69f0/libs/ui_content/include/atlas/ui_content/document.hpp#L49)

Explicit Flow screen context; reusable widgets require host binding.

<a name="structatlas_1_1ui__content_1_1event__action_1af482fe4620edc8fa55c946c5a15ba0ee"></a>

### `route`

```cpp
std::string atlas::ui_content::event_action::route {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e645b366565e5da2d874fe644269752527de69f0/libs/ui_content/include/atlas/ui_content/document.hpp#L50)

Exact permitted route ID, never a path or display label.

<a name="structatlas_1_1ui__content_1_1event__action_1abf0d62cfba179807daf805346b7e5976"></a>

### `arguments`

```cpp
std::vector<mvvm::value> atlas::ui_content::event_action::arguments {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e645b366565e5da2d874fe644269752527de69f0/libs/ui_content/include/atlas/ui_content/document.hpp#L51)

Exact typed scalar constants.

<a name="structatlas_1_1ui__content_1_1event__action_1a9a6b42e654d76424b68af8f3d92026b2"></a>

### `input_action`

```cpp
std::uint32_t atlas::ui_content::event_action::input_action = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e645b366565e5da2d874fe644269752527de69f0/libs/ui_content/include/atlas/ui_content/document.hpp#L52)

Optional performed semantic activation identity.

<a name="structatlas_1_1ui__content_1_1event__action_1a8581f555db09d7a2cd30aa387eb5ee5d"></a>

### `region`

```cpp
std::string atlas::ui_content::event_action::region {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e645b366565e5da2d874fe644269752527de69f0/libs/ui_content/include/atlas/ui_content/document.hpp#L53)

Optional explicit Tab Group/Submenu Area navigation scope.

