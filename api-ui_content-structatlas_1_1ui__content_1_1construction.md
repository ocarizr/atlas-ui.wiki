# atlas::ui_content::construction

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/38bc9bb83a85143a4e166149035e81eb5884a89c/libs/ui_content/include/atlas/ui_content/instance.hpp#L45)

Explicit startup services borrowed or retained by a composed UI instance.

## Public Attrib

<a name="structatlas_1_1ui__content_1_1construction_1abfd2753f6dc5c34093607ab9ae760cf1"></a>

### `storage`

```cpp
streaming::catalog_streamer& atlas::ui_content::construction::storage
```

[Source](https://github.com/ocarizr/atlas-ui/blob/38bc9bb83a85143a4e166149035e81eb5884a89c/libs/ui_content/include/atlas/ui_content/instance.hpp#L47)

Owner-only bootstrap reads; never call from a job.

<a name="structatlas_1_1ui__content_1_1construction_1af95499933f08b587a4321a9ed7a94684"></a>

### `factories`

```cpp
std::span<const prepared_model> atlas::ui_content::construction::factories {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/38bc9bb83a85143a4e166149035e81eb5884a89c/libs/ui_content/include/atlas/ui_content/instance.hpp#L48)

Optional prepared native models.

<a name="structatlas_1_1ui__content_1_1construction_1a2c1eba8ad0f63d88e92da80c180123e2"></a>

### `memory`

```cpp
std::shared_ptr<std::pmr::memory_resource> atlas::ui_content::construction::memory {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/38bc9bb83a85143a4e166149035e81eb5884a89c/libs/ui_content/include/atlas/ui_content/instance.hpp#L49)

Retained host memory resource.

<a name="structatlas_1_1ui__content_1_1construction_1a5af4c34fb0a91abaf4a8117d4f0ea8bf"></a>

### `diagnostics`

```cpp
diagnostics::services atlas::ui_content::construction::diagnostics {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/38bc9bb83a85143a4e166149035e81eb5884a89c/libs/ui_content/include/atlas/ui_content/instance.hpp#L50)

Optional logs and CPU profiling.

<a name="structatlas_1_1ui__content_1_1construction_1a1b47eae15e5389c6cf2fd663b426f334"></a>

### `reads`

```cpp
streaming::read_options atlas::ui_content::construction::reads {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/38bc9bb83a85143a4e166149035e81eb5884a89c/libs/ui_content/include/atlas/ui_content/instance.hpp#L51)

Shared priority and cancellation for bootstrap.

<a name="structatlas_1_1ui__content_1_1construction_1a58cf9520e6e8d1b3992389215207e72d"></a>

### `script_diagnostics`

```cpp
scripting::script_diagnostics_options atlas::ui_content::construction::script_diagnostics {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/38bc9bb83a85143a4e166149035e81eb5884a89c/libs/ui_content/include/atlas/ui_content/instance.hpp#L52)

Explicit Lua opt-in.

<a name="structatlas_1_1ui__content_1_1construction_1adf9c2f0d70a4e9a221112ce48a807080"></a>

### `services`

```cpp
std::span<const scripting::service_definition> atlas::ui_content::construction::services {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/38bc9bb83a85143a4e166149035e81eb5884a89c/libs/ui_content/include/atlas/ui_content/instance.hpp#L53)

Host capabilities at startup.

<a name="structatlas_1_1ui__content_1_1construction_1abeec63d339f186f00c3e5e1f1a96f84d"></a>

### `materials`

```cpp
std::span<const prepared_material> atlas::ui_content::construction::materials {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/38bc9bb83a85143a4e166149035e81eb5884a89c/libs/ui_content/include/atlas/ui_content/instance.hpp#L54)

Optional prepared authored materials.

<a name="structatlas_1_1ui__content_1_1construction_1ab1431f41ef8064378b0dd016a5a76865"></a>

### `model_schemas`

```cpp
std::span<const prepared_model_schema> atlas::ui_content::construction::model_schemas {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/38bc9bb83a85143a4e166149035e81eb5884a89c/libs/ui_content/include/atlas/ui_content/instance.hpp#L55)

Optional prepared schemas.

<a name="structatlas_1_1ui__content_1_1construction_1a7f21dc6ff430910e6d1e60b844d826df"></a>

### `staged`

```cpp
std::optional<std::span<const staged_asset> > atlas::ui_content::construction::staged {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/38bc9bb83a85143a4e166149035e81eb5884a89c/libs/ui_content/include/atlas/ui_content/instance.hpp#L56)

When set, all reads must be staged.

<a name="structatlas_1_1ui__content_1_1construction_1a92f9cc6d8c44d2bbe201115e573376dd"></a>

### `navigation`

```cpp
std::span<const flow_control> atlas::ui_content::construction::navigation {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/38bc9bb83a85143a4e166149035e81eb5884a89c/libs/ui_content/include/atlas/ui_content/instance.hpp#L57)

Optional graph-authored control routes.

<a name="structatlas_1_1ui__content_1_1construction_1ae24ae876766b131a546cd10153895e4c"></a>

### `navigate`

```cpp
std::function<bool(std::string_view)> atlas::ui_content::construction::navigate {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/38bc9bb83a85143a4e166149035e81eb5884a89c/libs/ui_content/include/atlas/ui_content/instance.hpp#L58)

Owner-only navigation admission.

<a name="structatlas_1_1ui__content_1_1construction_1a4fda74cf694241c23221cd20abb5f550"></a>

### `dispatch_event`

```cpp
std::function<void(const event_action&)> atlas::ui_content::construction::dispatch_event {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/38bc9bb83a85143a4e166149035e81eb5884a89c/libs/ui_content/include/atlas/ui_content/instance.hpp#L60)

Optional owner Flow/registry bridge.

<a name="structatlas_1_1ui__content_1_1construction_1a1a9883c5b462d9206c26e8d5045d4bb6"></a>

### `palette`

```cpp
std::shared_ptr<ui::palette_context> atlas::ui_content::construction::palette {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/38bc9bb83a85143a4e166149035e81eb5884a89c/libs/ui_content/include/atlas/ui_content/instance.hpp#L61)

Owner palette; preview/chrome may differ.

