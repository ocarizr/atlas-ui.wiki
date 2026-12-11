# atlas::ui_content::flow_document

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/74a4bd9c6b2c8b2f97e9fdaac7795478f94f6b29/libs/ui_content/include/atlas/ui_content/flow.hpp#L83)

Data contract consumed by XML, tooling and the runtime.

## Public Attrib

<a name="structatlas_1_1ui__content_1_1flow__document_1a664bb47374c2719e4e5e02d1c78341d1"></a>

### `regions`

```cpp
std::vector<flow_region> atlas::ui_content::flow_document::regions
```

[Source](https://github.com/ocarizr/atlas-ui/blob/74a4bd9c6b2c8b2f97e9fdaac7795478f94f6b29/libs/ui_content/include/atlas/ui_content/flow.hpp#L85)

Parent relationships form a rooted tree.

<a name="structatlas_1_1ui__content_1_1flow__document_1ab7cce8b14fb92d78330b470ecdaa7c2a"></a>

### `screens`

```cpp
std::vector<flow_screen> atlas::ui_content::flow_document::screens
```

[Source](https://github.com/ocarizr/atlas-ui/blob/74a4bd9c6b2c8b2f97e9fdaac7795478f94f6b29/libs/ui_content/include/atlas/ui_content/flow.hpp#L86)

Authored screen names and asset references.

<a name="structatlas_1_1ui__content_1_1flow__document_1aa3b579b2fc6fb5aa88216afa4800c719"></a>

### `parameters`

```cpp
std::vector<flow_parameter> atlas::ui_content::flow_document::parameters
```

[Source](https://github.com/ocarizr/atlas-ui/blob/74a4bd9c6b2c8b2f97e9fdaac7795478f94f6b29/libs/ui_content/include/atlas/ui_content/flow.hpp#L87)

Exact typed defaults.

<a name="structatlas_1_1ui__content_1_1flow__document_1af52bb93b13d98d653e5ced127e6230f0"></a>

### `transitions`

```cpp
std::vector<flow_transition> atlas::ui_content::flow_document::transitions
```

[Source](https://github.com/ocarizr/atlas-ui/blob/74a4bd9c6b2c8b2f97e9fdaac7795478f94f6b29/libs/ui_content/include/atlas/ui_content/flow.hpp#L88)

Stable declaration order.

