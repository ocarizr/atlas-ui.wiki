# atlas::ui_content::generation_limits

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/55feba90698698f386e781d1de484023a2aa6a62/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L56)

Aggregate owner admission includes live entries and transient replacement state.

## Public Attrib

<a name="structatlas_1_1ui__content_1_1generation__limits_1ae5a9c47cd49efb1bc1b613e465ac90a9"></a>

### `max_hosts`

```cpp
std::size_t atlas::ui_content::generation_limits::max_hosts = 64
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55feba90698698f386e781d1de484023a2aa6a62/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L58)

Independent collection subscriptions.

<a name="structatlas_1_1ui__content_1_1generation__limits_1a024079aecd7635738095b133f124b4b1"></a>

### `max_cells`

```cpp
std::size_t atlas::ui_content::generation_limits::max_cells = 256
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55feba90698698f386e781d1de484023a2aa6a62/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L59)

Across all hosts, including explicit empty cells.

<a name="structatlas_1_1ui__content_1_1generation__limits_1a716f7ccb9fea0fa153a19405bae00b90"></a>

### `max_nodes_per_cell`

```cpp
std::size_t atlas::ui_content::generation_limits::max_nodes_per_cell = 32
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55feba90698698f386e781d1de484023a2aa6a62/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L60)

Nested nodes including each root.

<a name="structatlas_1_1ui__content_1_1generation__limits_1a74bac5480eb20994c6862e87fcfcde28"></a>

### `max_bindings_per_cell`

```cpp
std::size_t atlas::ui_content::generation_limits::max_bindings_per_cell = 32
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55feba90698698f386e781d1de484023a2aa6a62/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L61)

Input registrations including the default root.

<a name="structatlas_1_1ui__content_1_1generation__limits_1acb0d7b9c013d672cff651efee0831efd"></a>

### `max_resources_per_cell`

```cpp
std::size_t atlas::ui_content::generation_limits::max_resources_per_cell = 32
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55feba90698698f386e781d1de484023a2aa6a62/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L62)

Retained RAII leases per cell.

<a name="structatlas_1_1ui__content_1_1generation__limits_1a351dac4300b3ed146de169f8cf587613"></a>

### `max_selected`

```cpp
std::size_t atlas::ui_content::generation_limits::max_selected = 256
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55feba90698698f386e781d1de484023a2aa6a62/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L63)

Logical selections, including temporarily excluded items.

<a name="structatlas_1_1ui__content_1_1generation__limits_1a88703de7006c6c9e96f111e748b07405"></a>

### `max_local_models`

```cpp
std::size_t atlas::ui_content::generation_limits::max_local_models = 512
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55feba90698698f386e781d1de484023a2aa6a62/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L64)

Includes staged and pending-retirement entry models.

<a name="structatlas_1_1ui__content_1_1generation__limits_1ae7acc2ea3801277de6772c7ab9568946"></a>

### `max_events_per_cell`

```cpp
std::size_t atlas::ui_content::generation_limits::max_events_per_cell = 64
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55feba90698698f386e781d1de484023a2aa6a62/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L65)

Authored semantic event routes across one template.

<a name="structatlas_1_1ui__content_1_1generation__limits_1a9af75b638a5dcd95804a1935e233bdfe"></a>

### `max_logical_cells`

```cpp
std::size_t atlas::ui_content::generation_limits::max_logical_cells = 65536
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55feba90698698f386e781d1de484023a2aa6a62/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L66)

Aggregate logical cells, separate from realization.

