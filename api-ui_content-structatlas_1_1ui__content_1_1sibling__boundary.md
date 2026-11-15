# atlas::ui_content::sibling_boundary

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/ui_content/include/atlas/ui_content/document.hpp#L41)

Authored edge relation resolved from a sibling ID during construction.

## Public Attrib

<a name="structatlas_1_1ui__content_1_1sibling__boundary_1a7da73df9bad28edd567763d069d3100a"></a>

### `source`

```cpp
std::string atlas::ui_content::sibling_boundary::source
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/ui_content/include/atlas/ui_content/document.hpp#L43)

Stable sibling ID.

<a name="structatlas_1_1ui__content_1_1sibling__boundary_1a674201947972265dbb82d70fbc1acf8a"></a>

### `side`

```cpp
ui::boundary_side atlas::ui_content::sibling_boundary::side = ui::boundary_side::after
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/ui_content/include/atlas/ui_content/document.hpp#L44)

Source/target edge pairing.

<a name="structatlas_1_1ui__content_1_1sibling__boundary_1a240dfcfb3b92c83fda4f4677572fec43"></a>

### `gap`

```cpp
float atlas::ui_content::sibling_boundary::gap = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/ui_content/include/atlas/ui_content/document.hpp#L45)

Logical separation.

<a name="structatlas_1_1ui__content_1_1sibling__boundary_1ab25062d560b6e1bb5de9e54aa7468806"></a>

### `sizing`

```cpp
ui::boundary_sizing atlas::ui_content::sibling_boundary::sizing = ui::boundary_sizing::desired
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/ui_content/include/atlas/ui_content/document.hpp#L46)

Axis allocation.

<a name="structatlas_1_1ui__content_1_1sibling__boundary_1a015890600373f146abe9b827d713ecad"></a>

### `overflow`

```cpp
ui::boundary_overflow atlas::ui_content::sibling_boundary::overflow = ui::boundary_overflow::allow
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/ui_content/include/atlas/ui_content/document.hpp#L47)

Incompatible bounds policy.

