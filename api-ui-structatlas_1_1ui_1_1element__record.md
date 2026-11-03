# atlas::ui::element_record

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/1f8d38323eb599afb237f18e69b43eceb04e14d6/libs/ui/include/atlas/ui/element_state.hpp#L28)

Copied per-element input; handles identify relationships without borrowing components.

## Public Attrib

<a name="structatlas_1_1ui_1_1element__record_1a76c432c842f6d9c38c125a8f61402772"></a>

### `target`

```cpp
element_handle atlas::ui::element_record::target
```

[Source](https://github.com/ocarizr/atlas-ui/blob/1f8d38323eb599afb237f18e69b43eceb04e14d6/libs/ui/include/atlas/ui/element_state.hpp#L30)

Session, slot and generation at capture time.

<a name="structatlas_1_1ui_1_1element__record_1aa9d0522f7ef1b10ab6da5b0457d8389c"></a>

### `parent`

```cpp
element_handle atlas::ui::element_record::parent
```

[Source](https://github.com/ocarizr/atlas-ui/blob/1f8d38323eb599afb237f18e69b43eceb04e14d6/libs/ui/include/atlas/ui/element_state.hpp#L31)

Empty for an independent root.

<a name="structatlas_1_1ui_1_1element__record_1a7e48ea41347ff9f3dca310322120e709"></a>

### `first_child`

```cpp
element_handle atlas::ui::element_record::first_child
```

[Source](https://github.com/ocarizr/atlas-ui/blob/1f8d38323eb599afb237f18e69b43eceb04e14d6/libs/ui/include/atlas/ui/element_state.hpp#L32)

First child in insertion order, or empty.

<a name="structatlas_1_1ui_1_1element__record_1a8df21731ba1d625d1d355db57129aa29"></a>

### `next_sibling`

```cpp
element_handle atlas::ui::element_record::next_sibling
```

[Source](https://github.com/ocarizr/atlas-ui/blob/1f8d38323eb599afb237f18e69b43eceb04e14d6/libs/ui/include/atlas/ui/element_state.hpp#L33)

Next child of the same parent, or empty.

<a name="structatlas_1_1ui_1_1element__record_1aedf9f2d463a396f00a84687b69d83bb8"></a>

### `requested`

```cpp
requested_properties atlas::ui::element_record::requested
```

[Source](https://github.com/ocarizr/atlas-ui/blob/1f8d38323eb599afb237f18e69b43eceb04e14d6/libs/ui/include/atlas/ui/element_state.hpp#L34)

Committed local scalar requests at capture time.

<a name="structatlas_1_1ui_1_1element__record_1a566b35b98517ecb42588170d8a935f13"></a>

### `dirty`

```cpp
invalidation atlas::ui::element_record::dirty
```

[Source](https://github.com/ocarizr/atlas-ui/blob/1f8d38323eb599afb237f18e69b43eceb04e14d6/libs/ui/include/atlas/ui/element_state.hpp#L35)

Local work flags at capture time.

