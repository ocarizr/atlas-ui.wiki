# atlas::ui_content::construction

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/999ae63f1dbdffc390cff4a43c7377a561aac7bf/libs/ui_content/include/atlas/ui_content/instance.hpp#L27)

Explicit startup services borrowed or retained by a composed UI instance.

## Public Attrib

<a name="structatlas_1_1ui__content_1_1construction_1abfd2753f6dc5c34093607ab9ae760cf1"></a>

### `storage`

```cpp
streaming::catalog_streamer& atlas::ui_content::construction::storage
```

[Source](https://github.com/ocarizr/atlas-ui/blob/999ae63f1dbdffc390cff4a43c7377a561aac7bf/libs/ui_content/include/atlas/ui_content/instance.hpp#L29)

Owner-only bootstrap reads; never call from a job.

<a name="structatlas_1_1ui__content_1_1construction_1af95499933f08b587a4321a9ed7a94684"></a>

### `factories`

```cpp
std::span<const prepared_model> atlas::ui_content::construction::factories {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/999ae63f1dbdffc390cff4a43c7377a561aac7bf/libs/ui_content/include/atlas/ui_content/instance.hpp#L30)

Optional prepared native models.

<a name="structatlas_1_1ui__content_1_1construction_1a2c1eba8ad0f63d88e92da80c180123e2"></a>

### `memory`

```cpp
std::shared_ptr<std::pmr::memory_resource> atlas::ui_content::construction::memory {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/999ae63f1dbdffc390cff4a43c7377a561aac7bf/libs/ui_content/include/atlas/ui_content/instance.hpp#L31)

Retained host memory resource.

<a name="structatlas_1_1ui__content_1_1construction_1a5af4c34fb0a91abaf4a8117d4f0ea8bf"></a>

### `diagnostics`

```cpp
diagnostics::services atlas::ui_content::construction::diagnostics {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/999ae63f1dbdffc390cff4a43c7377a561aac7bf/libs/ui_content/include/atlas/ui_content/instance.hpp#L32)

Optional logs and CPU profiling.

<a name="structatlas_1_1ui__content_1_1construction_1a1b47eae15e5389c6cf2fd663b426f334"></a>

### `reads`

```cpp
streaming::read_options atlas::ui_content::construction::reads {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/999ae63f1dbdffc390cff4a43c7377a561aac7bf/libs/ui_content/include/atlas/ui_content/instance.hpp#L33)

Shared priority and cancellation for bootstrap.

<a name="structatlas_1_1ui__content_1_1construction_1a58cf9520e6e8d1b3992389215207e72d"></a>

### `script_diagnostics`

```cpp
scripting::script_diagnostics_options atlas::ui_content::construction::script_diagnostics {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/999ae63f1dbdffc390cff4a43c7377a561aac7bf/libs/ui_content/include/atlas/ui_content/instance.hpp#L34)

Explicit Lua opt-in.

<a name="structatlas_1_1ui__content_1_1construction_1adf9c2f0d70a4e9a221112ce48a807080"></a>

### `services`

```cpp
std::span<const scripting::service_definition> atlas::ui_content::construction::services {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/999ae63f1dbdffc390cff4a43c7377a561aac7bf/libs/ui_content/include/atlas/ui_content/instance.hpp#L35)

Host capabilities at startup.

<a name="structatlas_1_1ui__content_1_1construction_1abeec63d339f186f00c3e5e1f1a96f84d"></a>

### `materials`

```cpp
std::span<const prepared_material> atlas::ui_content::construction::materials {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/999ae63f1dbdffc390cff4a43c7377a561aac7bf/libs/ui_content/include/atlas/ui_content/instance.hpp#L36)

Optional prepared authored materials.

