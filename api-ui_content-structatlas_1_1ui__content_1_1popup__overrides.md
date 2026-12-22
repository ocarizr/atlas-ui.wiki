# atlas::ui_content::popup_overrides

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/e645b366565e5da2d874fe644269752527de69f0/libs/ui_content/include/atlas/ui_content/flow.hpp#L21)

Per-instance overrides inherit every unspecified popup default.

## Public Attrib

<a name="structatlas_1_1ui__content_1_1popup__overrides_1a29257ccda0c89770a256d67219b14d87"></a>

### `modal`

```cpp
std::optional<bool> atlas::ui_content::popup_overrides::modal {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e645b366565e5da2d874fe644269752527de69f0/libs/ui_content/include/atlas/ui_content/flow.hpp#L23)

Explicit input ownership override.

<a name="structatlas_1_1ui__content_1_1popup__overrides_1a90ef933eb6d0c29ea8e86f2a766a6afa"></a>

### `dismiss_outside`

```cpp
std::optional<bool> atlas::ui_content::popup_overrides::dismiss_outside {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e645b366565e5da2d874fe644269752527de69f0/libs/ui_content/include/atlas/ui_content/flow.hpp#L24)

Explicit outside dismissal override.

<a name="structatlas_1_1ui__content_1_1popup__overrides_1a6d6ea6a53499df967358187d588b26a1"></a>

### `dismiss_back`

```cpp
std::optional<bool> atlas::ui_content::popup_overrides::dismiss_back {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e645b366565e5da2d874fe644269752527de69f0/libs/ui_content/include/atlas/ui_content/flow.hpp#L25)

Explicit Back dismissal override.

## Public Func

<a name="structatlas_1_1ui__content_1_1popup__overrides_1a91d97657becca0aad7c01eb5020d2c9e"></a>

### `operator==`

```cpp
bool atlas::ui_content::popup_overrides::operator==(const popup_overrides &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e645b366565e5da2d874fe644269752527de69f0/libs/ui_content/include/atlas/ui_content/flow.hpp#L26)

Exact authored override values.

