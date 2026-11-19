# atlas::ui_content::prepared_flow

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/eb23c1666fd2ae2f02531decda0bc421fd5c0d70/libs/ui_content/include/atlas/ui_content/prepared.hpp#L62)

Prepared Flow graph and catalog bindings, independent of physical storage.

## Public Attrib

<a name="structatlas_1_1ui__content_1_1prepared__flow_1af2576ff71f09dc92432bc11181798043"></a>

### `source`

```cpp
prepared_dependency atlas::ui_content::prepared_flow::source
```

[Source](https://github.com/ocarizr/atlas-ui/blob/eb23c1666fd2ae2f02531decda0bc421fd5c0d70/libs/ui_content/include/atlas/ui_content/prepared.hpp#L64)

Original Flow asset identity and revision.

<a name="structatlas_1_1ui__content_1_1prepared__flow_1aa46186f09bffa5a35ef2d7063ba17d88"></a>

### `graph`

```cpp
flow_document atlas::ui_content::prepared_flow::graph
```

[Source](https://github.com/ocarizr/atlas-ui/blob/eb23c1666fd2ae2f02531decda0bc421fd5c0d70/libs/ui_content/include/atlas/ui_content/prepared.hpp#L65)

Validated authoring graph used by the normal runtime.

<a name="structatlas_1_1ui__content_1_1prepared__flow_1a0e90276f2833904d1a6ad2053822d171"></a>

### `screens`

```cpp
std::vector<prepared_flow_screen> atlas::ui_content::prepared_flow::screens
```

[Source](https://github.com/ocarizr/atlas-ui/blob/eb23c1666fd2ae2f02531decda0bc421fd5c0d70/libs/ui_content/include/atlas/ui_content/prepared.hpp#L66)

Sorted distinct UI dependency contracts.

