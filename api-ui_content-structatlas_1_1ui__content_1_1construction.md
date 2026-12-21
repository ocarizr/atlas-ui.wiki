# atlas::ui_content::construction

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/c4142edda8f29505f116ab2d2948daf3cb31f4c0/libs/ui_content/include/atlas/ui_content/instance.hpp#L61)

Explicit startup services borrowed or retained by a composed UI instance.

## Public Attrib

<a name="structatlas_1_1ui__content_1_1construction_1abfd2753f6dc5c34093607ab9ae760cf1"></a>

### `storage`

```cpp
streaming::catalog_streamer& atlas::ui_content::construction::storage
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4142edda8f29505f116ab2d2948daf3cb31f4c0/libs/ui_content/include/atlas/ui_content/instance.hpp#L63)

Owner-only bootstrap reads; never call from a job.

<a name="structatlas_1_1ui__content_1_1construction_1af95499933f08b587a4321a9ed7a94684"></a>

### `factories`

```cpp
std::span<const prepared_model> atlas::ui_content::construction::factories {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4142edda8f29505f116ab2d2948daf3cb31f4c0/libs/ui_content/include/atlas/ui_content/instance.hpp#L64)

Optional prepared native models.

<a name="structatlas_1_1ui__content_1_1construction_1a2c1eba8ad0f63d88e92da80c180123e2"></a>

### `memory`

```cpp
std::shared_ptr<std::pmr::memory_resource> atlas::ui_content::construction::memory {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4142edda8f29505f116ab2d2948daf3cb31f4c0/libs/ui_content/include/atlas/ui_content/instance.hpp#L65)

Retained host memory resource.

<a name="structatlas_1_1ui__content_1_1construction_1a5af4c34fb0a91abaf4a8117d4f0ea8bf"></a>

### `diagnostics`

```cpp
diagnostics::services atlas::ui_content::construction::diagnostics {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4142edda8f29505f116ab2d2948daf3cb31f4c0/libs/ui_content/include/atlas/ui_content/instance.hpp#L66)

Optional logs and CPU profiling.

<a name="structatlas_1_1ui__content_1_1construction_1a1b47eae15e5389c6cf2fd663b426f334"></a>

### `reads`

```cpp
streaming::read_options atlas::ui_content::construction::reads {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4142edda8f29505f116ab2d2948daf3cb31f4c0/libs/ui_content/include/atlas/ui_content/instance.hpp#L67)

Shared priority and cancellation for bootstrap.

<a name="structatlas_1_1ui__content_1_1construction_1a58cf9520e6e8d1b3992389215207e72d"></a>

### `script_diagnostics`

```cpp
scripting::script_diagnostics_options atlas::ui_content::construction::script_diagnostics {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4142edda8f29505f116ab2d2948daf3cb31f4c0/libs/ui_content/include/atlas/ui_content/instance.hpp#L68)

Explicit Lua opt-in.

<a name="structatlas_1_1ui__content_1_1construction_1adf9c2f0d70a4e9a221112ce48a807080"></a>

### `services`

```cpp
std::span<const scripting::service_definition> atlas::ui_content::construction::services {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4142edda8f29505f116ab2d2948daf3cb31f4c0/libs/ui_content/include/atlas/ui_content/instance.hpp#L69)

Host capabilities at startup.

<a name="structatlas_1_1ui__content_1_1construction_1abeec63d339f186f00c3e5e1f1a96f84d"></a>

### `materials`

```cpp
std::span<const prepared_material> atlas::ui_content::construction::materials {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4142edda8f29505f116ab2d2948daf3cb31f4c0/libs/ui_content/include/atlas/ui_content/instance.hpp#L70)

Optional prepared authored materials.

<a name="structatlas_1_1ui__content_1_1construction_1ab1431f41ef8064378b0dd016a5a76865"></a>

### `model_schemas`

```cpp
std::span<const prepared_model_schema> atlas::ui_content::construction::model_schemas {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4142edda8f29505f116ab2d2948daf3cb31f4c0/libs/ui_content/include/atlas/ui_content/instance.hpp#L71)

Optional prepared schemas.

<a name="structatlas_1_1ui__content_1_1construction_1a7f21dc6ff430910e6d1e60b844d826df"></a>

### `staged`

```cpp
std::optional<std::span<const staged_asset> > atlas::ui_content::construction::staged {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4142edda8f29505f116ab2d2948daf3cb31f4c0/libs/ui_content/include/atlas/ui_content/instance.hpp#L72)

When set, all reads must be staged.

<a name="structatlas_1_1ui__content_1_1construction_1a92f9cc6d8c44d2bbe201115e573376dd"></a>

### `navigation`

```cpp
std::span<const flow_control> atlas::ui_content::construction::navigation {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4142edda8f29505f116ab2d2948daf3cb31f4c0/libs/ui_content/include/atlas/ui_content/instance.hpp#L73)

Optional graph-authored control routes.

<a name="structatlas_1_1ui__content_1_1construction_1ae24ae876766b131a546cd10153895e4c"></a>

### `navigate`

```cpp
std::function<bool(std::string_view)> atlas::ui_content::construction::navigate {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4142edda8f29505f116ab2d2948daf3cb31f4c0/libs/ui_content/include/atlas/ui_content/instance.hpp#L74)

Owner-only navigation admission.

<a name="structatlas_1_1ui__content_1_1construction_1a4fda74cf694241c23221cd20abb5f550"></a>

### `dispatch_event`

```cpp
std::function<void(const event_action&)> atlas::ui_content::construction::dispatch_event {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4142edda8f29505f116ab2d2948daf3cb31f4c0/libs/ui_content/include/atlas/ui_content/instance.hpp#L76)

Optional owner Flow/registry bridge.

<a name="structatlas_1_1ui__content_1_1construction_1a1a9883c5b462d9206c26e8d5045d4bb6"></a>

### `palette`

```cpp
std::shared_ptr<ui::palette_context> atlas::ui_content::construction::palette {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4142edda8f29505f116ab2d2948daf3cb31f4c0/libs/ui_content/include/atlas/ui_content/instance.hpp#L77)

Owner palette; preview/chrome may differ.

<a name="structatlas_1_1ui__content_1_1construction_1a7234ff5f39381029681318d6fc989dfd"></a>

### `widgets`

```cpp
std::span<const prepared_widget> atlas::ui_content::construction::widgets {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4142edda8f29505f116ab2d2948daf3cb31f4c0/libs/ui_content/include/atlas/ui_content/instance.hpp#L79)

Optional prepared/native entry template sources.

<a name="structatlas_1_1ui__content_1_1construction_1a9a13673e7f2cf6379dea565f777928b8"></a>

### `generation`

```cpp
generation_limits atlas::ui_content::construction::generation {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4142edda8f29505f116ab2d2948daf3cb31f4c0/libs/ui_content/include/atlas/ui_content/instance.hpp#L80)

Explicit aggregate entry admission and cleanup budgets.

<a name="structatlas_1_1ui__content_1_1construction_1aec3f8bfdbc929b449465609fe66b3309"></a>

### `dispatch_entry_event`

```cpp
std::function<void(const entry_ticket&, const event_action&)> atlas::ui_content::construction::dispatch_entry_event {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4142edda8f29505f116ab2d2948daf3cb31f4c0/libs/ui_content/include/atlas/ui_content/instance.hpp#L82)

Scoped owner bridge.

<a name="structatlas_1_1ui__content_1_1construction_1ab9261a0fbb48e01243d1ec31c3ca2ec0"></a>

### `immutable_collections`

```cpp
std::span<const immutable_collection_source> atlas::ui_content::construction::immutable_collections {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4142edda8f29505f116ab2d2948daf3cb31f4c0/libs/ui_content/include/atlas/ui_content/instance.hpp#L84)

Read-only source captures.

<a name="structatlas_1_1ui__content_1_1construction_1ac32cc35cff4467d419470c7611b466a5"></a>

### `activate_widget_behavior`

```cpp
bool atlas::ui_content::construction::activate_widget_behavior =
true
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4142edda8f29505f116ab2d2948daf3cb31f4c0/libs/ui_content/include/atlas/ui_content/instance.hpp#L85)

Design preview can inspect models without running Lua.

<a name="structatlas_1_1ui__content_1_1construction_1a31ac5ab7ec6eadffa192a4810ea01f97"></a>

### `dispatch_animation_event`

```cpp
std::function<void(const animation_event&)> atlas::ui_content::construction::dispatch_animation_event {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4142edda8f29505f116ab2d2948daf3cb31f4c0/libs/ui_content/include/atlas/ui_content/instance.hpp#L87)

Native cue bridge.

