# atlas::ui::element_record

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui/include/atlas/ui/element_state.hpp#L33)

Copied per-element input; handles identify relationships without borrowing components.

## Public Attrib

<a name="structatlas_1_1ui_1_1element__record_1a76c432c842f6d9c38c125a8f61402772"></a>

### `target`

```cpp
element_handle atlas::ui::element_record::target
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui/include/atlas/ui/element_state.hpp#L35)

Session, slot and generation at capture time.

<a name="structatlas_1_1ui_1_1element__record_1aa9d0522f7ef1b10ab6da5b0457d8389c"></a>

### `parent`

```cpp
element_handle atlas::ui::element_record::parent
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui/include/atlas/ui/element_state.hpp#L36)

Empty for an independent root.

<a name="structatlas_1_1ui_1_1element__record_1a7e48ea41347ff9f3dca310322120e709"></a>

### `first_child`

```cpp
element_handle atlas::ui::element_record::first_child
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui/include/atlas/ui/element_state.hpp#L37)

First child in insertion order, or empty.

<a name="structatlas_1_1ui_1_1element__record_1a8df21731ba1d625d1d355db57129aa29"></a>

### `next_sibling`

```cpp
element_handle atlas::ui::element_record::next_sibling
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui/include/atlas/ui/element_state.hpp#L38)

Next child of the same parent, or empty.

<a name="structatlas_1_1ui_1_1element__record_1aedf9f2d463a396f00a84687b69d83bb8"></a>

### `requested`

```cpp
requested_properties atlas::ui::element_record::requested
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui/include/atlas/ui/element_state.hpp#L39)

Committed local scalar requests at capture time.

<a name="structatlas_1_1ui_1_1element__record_1a566b35b98517ecb42588170d8a935f13"></a>

### `dirty`

```cpp
invalidation atlas::ui::element_record::dirty
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui/include/atlas/ui/element_state.hpp#L40)

Local work flags at capture time.

<a name="structatlas_1_1ui_1_1element__record_1a46c8a8163cd29c277f6e51b8813e8d41"></a>

### `layout`

```cpp
layout_style atlas::ui::element_record::layout {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui/include/atlas/ui/element_state.hpp#L41)

Geometry inputs independent of visual visibility.

<a name="structatlas_1_1ui_1_1element__record_1aa893bbb9dcd3b2948c510258081ad506"></a>

### `panel`

```cpp
panel_layout atlas::ui::element_record::panel {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui/include/atlas/ui/element_state.hpp#L42)

Typed parent policy; defaults to overlay.

<a name="structatlas_1_1ui_1_1element__record_1ac29a1e988604e581f68f692a2177bce7"></a>

### `visual`

```cpp
visual_style atlas::ui::element_record::visual {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui/include/atlas/ui/element_state.hpp#L43)

Transform origin does not affect layout measurement.

<a name="structatlas_1_1ui_1_1element__record_1a73f942985677ecbeca96d197ace7a2da"></a>

### `paint`

```cpp
paint_style atlas::ui::element_record::paint {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui/include/atlas/ui/element_state.hpp#L44)

Optional background, clip and stacking metadata.

<a name="structatlas_1_1ui_1_1element__record_1a7d4353c0fd9d980fde3f5d87fda048cd"></a>

### `text`

```cpp
std::shared_ptr<const std::string> atlas::ui::element_record::text {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui/include/atlas/ui/element_state.hpp#L45)

Retained caption for host text presentation.

