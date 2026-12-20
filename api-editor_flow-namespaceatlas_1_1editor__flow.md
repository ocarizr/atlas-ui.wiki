# atlas::editor_flow

[Library index](library-editor_flow)

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/editor_flow/include/atlas/editor_flow/canvas.hpp#L9)



- [atlas::editor_flow::authored_condition](api-editor_flow-structatlas_1_1editor__flow_1_1authored__condition)

- [atlas::editor_flow::canvas](api-editor_flow-classatlas_1_1editor__flow_1_1canvas)

- [atlas::editor_flow::canvas_colors](api-editor_flow-structatlas_1_1editor__flow_1_1canvas__colors)

- [atlas::editor_flow::canvas_label](api-editor_flow-structatlas_1_1editor__flow_1_1canvas__label)

- [atlas::editor_flow::document](api-editor_flow-structatlas_1_1editor__flow_1_1document)

- [atlas::editor_flow::item_layout](api-editor_flow-structatlas_1_1editor__flow_1_1item__layout)

- [atlas::editor_flow::item_ref](api-editor_flow-structatlas_1_1editor__flow_1_1item__ref)

- [atlas::editor_flow::persistence](api-editor_flow-classatlas_1_1editor__flow_1_1persistence)

- [atlas::editor_flow::point](api-editor_flow-structatlas_1_1editor__flow_1_1point)

- [atlas::editor_flow::preview](api-editor_flow-classatlas_1_1editor__flow_1_1preview)

- [atlas::editor_flow::preview_screen](api-editor_flow-structatlas_1_1editor__flow_1_1preview__screen)

- [atlas::editor_flow::runtime_candidate](api-editor_flow-classatlas_1_1editor__flow_1_1runtime__candidate)

- [atlas::editor_flow::session](api-editor_flow-classatlas_1_1editor__flow_1_1session)

- [atlas::editor_flow::storage](api-editor_flow-structatlas_1_1editor__flow_1_1storage)

- [atlas::editor_flow::transition_conditions](api-editor_flow-structatlas_1_1editor__flow_1_1transition__conditions)

- [atlas::editor_flow::traversal_plan](api-editor_flow-structatlas_1_1editor__flow_1_1traversal__plan)

- [atlas::editor_flow::workspace](api-editor_flow-classatlas_1_1editor__flow_1_1workspace)

## Enum

<a name="document_8hpp_1aed5f8f39a0eb6981ae591de5415771d5"></a>

### `item_kind`

```cpp
item_kind
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/editor_flow/include/atlas/editor_flow/document.hpp#L11)

Identities belong to separate stable namespaces, independent of display labels.

<a name="document_8hpp_1aed5f8f39a0eb6981ae591de5415771d5a334c4a4c42fdb79d7ebc3e73b517e6f8"></a>

#### `none`

No selected item.

<a name="document_8hpp_1aed5f8f39a0eb6981ae591de5415771d5a960db2ed82202a9706b97775a4269378"></a>

#### `region`

Runtime region identity.

<a name="document_8hpp_1aed5f8f39a0eb6981ae591de5415771d5a599eba19aa93a929cb8589f148b8a6c4"></a>

#### `screen`

Runtime screen/node identity.

<a name="document_8hpp_1aed5f8f39a0eb6981ae591de5415771d5a1e3057527650f36abc8cfa0131920cda"></a>

#### `transition`

Runtime route/edge identity.

## Typedef

<a name="preview_8hpp_1a6011b254818ffb4a18b2d8007eba9c51"></a>

### `preview_registration`

```cpp
using atlas::editor_flow::preview_registration = std::function<void(scripting::domain&)>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/editor_flow/include/atlas/editor_flow/preview.hpp#L13)

Configure callable implementations from immutable native/Lua registration snapshots.

<a name="session_8hpp_1a5f8fb495a23e2183635730487791d531"></a>

### `asset_check`

```cpp
using atlas::editor_flow::asset_check = std::function<bool(assets::asset_ref)>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/editor_flow/include/atlas/editor_flow/session.hpp#L12)

Optional catalog-snapshot check; no storage is opened by the authoring library.

## Func

<a name="document_8hpp_1a99f0d44a45398210086c2b47803bee06"></a>

### `validate`

```cpp
void atlas::editor_flow::validate(const document &source)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/editor_flow/include/atlas/editor_flow/document.hpp#L64)

Check draft shape, identities and budgets without requiring a runnable graph.

<a name="document_8hpp_1a7efc92a4e4b93d44a2f83c3e707b9494"></a>

### `read_xml`

```cpp
document atlas::editor_flow::read_xml(ui_content::xml_source source)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/editor_flow/include/atlas/editor_flow/document.hpp#L66)

Read strict version 1 authoring XML; incomplete graph references remain authored.

<a name="document_8hpp_1a990eea60af39c134846fb82b476edba5"></a>

### `write_xml`

```cpp
std::string atlas::editor_flow::write_xml(const document &source)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/editor_flow/include/atlas/editor_flow/document.hpp#L68)

Emit canonical version 1 authoring XML without filesystem access.

<a name="document_8hpp_1a0c5580324df3f81afea9ed17f0a6acab"></a>

### `import_runtime`

```cpp
document atlas::editor_flow::import_runtime(std::string id, ui_content::xml_source source)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/editor_flow/include/atlas/editor_flow/document.hpp#L70)

Explicitly import strict runtime Flow XML while preserving every persistent identity.

<a name="inspector_8hpp_1a1973c5a0c553d51cd395ea457af694ab"></a>

### `callable_choices`

```cpp
std::vector< scripting::callable_descriptor > atlas::editor_flow::callable_choices(const scripting::domain &scripts, scripting::callable_kind kind)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/editor_flow/include/atlas/editor_flow/inspector.hpp#L13)

Filter a registered metadata snapshot without invoking native or Lua behavior.

<a name="inspector_8hpp_1a1d63aaf59f5f5007cd769bed87bf3d67"></a>

### `default_arguments`

```cpp
std::vector< mvvm::value > atlas::editor_flow::default_arguments(const scripting::callable_descriptor &descriptor)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/editor_flow/include/atlas/editor_flow/inspector.hpp#L16)

Materialize explicit defaults; required parameters receive their exact neutral scalar.

<a name="inspector_8hpp_1a1199643abe4f7cf3c5164a74bdae5816"></a>

### `validate_arguments`

```cpp
void atlas::editor_flow::validate_arguments(const scripting::callable_descriptor &descriptor, const std::vector< mvvm::value > &arguments)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/editor_flow/include/atlas/editor_flow/inspector.hpp#L18)

Reject arity/type/enum mismatches before creating a binding.

<a name="inspector_8hpp_1a51e3e97d0d1e9f622efd03b2eb2aadb2"></a>

### `route_choices`

```cpp
std::vector< ui_content::flow_transition > atlas::editor_flow::route_choices(const document &graph, std::string_view screen)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/editor_flow/include/atlas/editor_flow/inspector.hpp#L21)

Only explicit outgoing routes appear, including distinct routes to one destination.

<a name="inspector_8hpp_1ab9bad15053d186afa71bb1a985250f05"></a>

### `supported_events`

```cpp
std::vector< ui_content::authored_event > atlas::editor_flow::supported_events(const ui_content::element &control)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/editor_flow/include/atlas/editor_flow/inspector.hpp#L25)

Reusable controls expose only their declared input and focus capabilities.

<a name="inspector_8hpp_1ab90291bf2ca91915a25afdfbf615adad"></a>

### `asset_choices`

```cpp
std::vector< assets::asset_record > atlas::editor_flow::asset_choices(const document &graph, std::string_view region, std::span< const assets::asset_record > catalog)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/editor_flow/include/atlas/editor_flow/inspector.hpp#L28)

Menu-owned regions list only the compatible explicit Submenu assets from a catalog.

<a name="inspector_8hpp_1a8643013d902181d978e636059f6be73d"></a>

### `bind_event`

```cpp
ui_content::document atlas::editor_flow::bind_event(ui_content::document source, std::string_view element, ui_content::event_action binding, const document &graph, std::span< const scripting::callable_descriptor > registry)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/editor_flow/include/atlas/editor_flow/inspector.hpp#L32)

Validate and replace the selected event binding in an independent UI-asset document.

<a name="inspector_8hpp_1a1f60bdb26f94f2c5529bb17c495647d8"></a>

### `resolve_conditions`

```cpp
std::vector< ui_content::flow_condition_binding > atlas::editor_flow::resolve_conditions(const document &source, scripting::domain &scripts)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/editor_flow/include/atlas/editor_flow/inspector.hpp#L36)

Bind persistent predicates to exact registry generations only at explicit preview apply.

<a name="inspector_8hpp_1aa8e0af76c379279df3f5f8ee3a24f778"></a>

### `validate_conditions`

```cpp
void atlas::editor_flow::validate_conditions(const document &source)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/editor_flow/include/atlas/editor_flow/inspector.hpp#L38)

Bound syntax validation allows missing registrations in saveable drafts.

<a name="persistence_8hpp_1a1a5d4276ea839184a0cd9e7dcac43a93"></a>

### `recovery_path`

```cpp
std::filesystem::path atlas::editor_flow::recovery_path(const std::filesystem::path &source)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/editor_flow/include/atlas/editor_flow/persistence.hpp#L24)

Keep recovery separate from source and from ordinary UI-document recovery files.

<a name="workspace_8hpp_1a8c90ce8f0ca7286c15a5508c0c1c11c6"></a>

### `targets_screen`

```cpp
bool atlas::editor_flow::targets_screen(ui_content::flow_operation operation)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/editor_flow/include/atlas/editor_flow/workspace.hpp#L65)

Operations taking an explicit destination.

<a name="workspace_8hpp_1aaa679c5debb7ac960bc6ad6a75bc21e2"></a>

### `operation_name`

```cpp
std::string_view atlas::editor_flow::operation_name(ui_content::flow_operation operation)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/editor_flow/include/atlas/editor_flow/workspace.hpp#L67)

Short human-readable operation vocabulary shared by graph and Inspector.

