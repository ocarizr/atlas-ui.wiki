# atlas::ui::accessible_element

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/682ddd736934a49a5ec05029102243f8c112c3b2/libs/ui/include/atlas/ui/accessibility.hpp#L14)

Sparse authoring metadata; default images and generic elements are not exposed.

## Public Attrib

<a name="structatlas_1_1ui_1_1accessible__element_1a2f729a2a4f2ffc3c4eae92eb9ddd23d1"></a>

### `role`

```cpp
accessibility::role atlas::ui::accessible_element::role = accessibility::role::group
```

[Source](https://github.com/ocarizr/atlas-ui/blob/682ddd736934a49a5ec05029102243f8c112c3b2/libs/ui/include/atlas/ui/accessibility.hpp#L16)

Explicit known control semantics.

<a name="structatlas_1_1ui_1_1accessible__element_1a722f61d808c8363b8b1189aa678bc9c1"></a>

### `name`

```cpp
std::string atlas::ui::accessible_element::name {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/682ddd736934a49a5ec05029102243f8c112c3b2/libs/ui/include/atlas/ui/accessibility.hpp#L17)

Literal accessible name.

<a name="structatlas_1_1ui_1_1accessible__element_1a083aff443fd16354aa09d1087ee7fde8"></a>

### `description`

```cpp
std::string atlas::ui::accessible_element::description {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/682ddd736934a49a5ec05029102243f8c112c3b2/libs/ui/include/atlas/ui/accessibility.hpp#L18)

Literal additional help.

<a name="structatlas_1_1ui_1_1accessible__element_1a07c66f2b4d59d1c1771af6aa295567df"></a>

### `name_key`

```cpp
std::string atlas::ui::accessible_element::name_key {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/682ddd736934a49a5ec05029102243f8c112c3b2/libs/ui/include/atlas/ui/accessibility.hpp#L19)

Optional localization key, replaces literal at publication.

<a name="structatlas_1_1ui_1_1accessible__element_1ab385167782111ac7c294f1fec7922070"></a>

### `description_key`

```cpp
std::string atlas::ui::accessible_element::description_key {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/682ddd736934a49a5ec05029102243f8c112c3b2/libs/ui/include/atlas/ui/accessibility.hpp#L20)

Optional localization key for help.

<a name="structatlas_1_1ui_1_1accessible__element_1a14cee0d9a1d63a20fed8a799505c4fb5"></a>

### `value`

```cpp
std::string atlas::ui::accessible_element::value {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/682ddd736934a49a5ec05029102243f8c112c3b2/libs/ui/include/atlas/ui/accessibility.hpp#L21)

Current read-only textual value.

<a name="structatlas_1_1ui_1_1accessible__element_1a390a11dbae76b77c4f24c28de44de006"></a>

### `invoke_action`

```cpp
std::uint32_t atlas::ui::accessible_element::invoke_action = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/682ddd736934a49a5ec05029102243f8c112c3b2/libs/ui/include/atlas/ui/accessibility.hpp#L22)

Existing semantic activation input action.

<a name="structatlas_1_1ui_1_1accessible__element_1a1cea01aa18730b6b135d0a0aed2c5ca9"></a>

### `select_action`

```cpp
std::uint32_t atlas::ui::accessible_element::select_action = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/682ddd736934a49a5ec05029102243f8c112c3b2/libs/ui/include/atlas/ui/accessibility.hpp#L23)

Existing semantic selection input action.

<a name="structatlas_1_1ui_1_1accessible__element_1a9b5695bb70776e1fcb202da2613f6371"></a>

### `selected`

```cpp
bool atlas::ui::accessible_element::selected = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/682ddd736934a49a5ec05029102243f8c112c3b2/libs/ui/include/atlas/ui/accessibility.hpp#L24)

Selection comes from application state, never inferred from focus.

<a name="structatlas_1_1ui_1_1accessible__element_1afebb9a80947cd2abe9060f96946d09a0"></a>

### `number`

```cpp
double atlas::ui::accessible_element::number = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/682ddd736934a49a5ec05029102243f8c112c3b2/libs/ui/include/atlas/ui/accessibility.hpp#L25)

Read-only numeric current value.

<a name="structatlas_1_1ui_1_1accessible__element_1a04c4073c2d2b6067d8e79c7cdb8c2a81"></a>

### `minimum`

```cpp
double atlas::ui::accessible_element::minimum = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/682ddd736934a49a5ec05029102243f8c112c3b2/libs/ui/include/atlas/ui/accessibility.hpp#L26)

Numeric lower bound.

<a name="structatlas_1_1ui_1_1accessible__element_1aa02041c2180cc09cbc242910aa88e3f7"></a>

### `maximum`

```cpp
double atlas::ui::accessible_element::maximum = 1
```

[Source](https://github.com/ocarizr/atlas-ui/blob/682ddd736934a49a5ec05029102243f8c112c3b2/libs/ui/include/atlas/ui/accessibility.hpp#L27)

Numeric upper bound.

<a name="structatlas_1_1ui_1_1accessible__element_1a90fdd75119bc6f7ce25bf538e2c01808"></a>

### `checked`

```cpp
bool atlas::ui::accessible_element::checked = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/682ddd736934a49a5ec05029102243f8c112c3b2/libs/ui/include/atlas/ui/accessibility.hpp#L28)

Current application checkbox state.

## Public Func

<a name="structatlas_1_1ui_1_1accessible__element_1a74aa37b1841e870b57b71212192a32cd"></a>

### `operator==`

```cpp
bool atlas::ui::accessible_element::operator==(const accessible_element &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/682ddd736934a49a5ec05029102243f8c112c3b2/libs/ui/include/atlas/ui/accessibility.hpp#L29)

Authored value equality.

