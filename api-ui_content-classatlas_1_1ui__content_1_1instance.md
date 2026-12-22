# atlas::ui_content::instance

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/instance.hpp#L94)

Own a tree, input routes, property subscriptions and one shared Lua domain.

## Public Static Func

<a name="classatlas_1_1ui__content_1_1instance_1a41855559da80b5878ed05d3b9dbe9de7"></a>

### `build`

```cpp
static std::unique_ptr< instance > atlas::ui_content::instance::build(const document &source, const construction &options)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/instance.hpp#L98)

Construct a private candidate; failure leaves any previous instance intact.

## Public Func

<a name="classatlas_1_1ui__content_1_1instance_1a86f91b1f5ae09240e855862c0e54249d"></a>

### `~instance`

```cpp
atlas::ui_content::instance::~instance()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/instance.hpp#L100)

Retire all registrations on the owner without invoking callbacks.

<a name="classatlas_1_1ui__content_1_1instance_1a9aad2cea523d1c0fa74836728a22b008"></a>

### `instance`

```cpp
atlas::ui_content::instance::instance(const instance &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/instance.hpp#L101)

A mutable composition has one owner.

<a name="classatlas_1_1ui__content_1_1instance_1a7a2f365be6ecc4bbb3fdb015183a2e09"></a>

### `operator=`

```cpp
instance & atlas::ui_content::instance::operator=(const instance &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/instance.hpp#L102)

A mutable composition has one owner.

<a name="classatlas_1_1ui__content_1_1instance_1aab7a4cb05a46840beb9c2e37056737bc"></a>

### `presentation`

```cpp
presentation_options atlas::ui_content::instance::presentation() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/instance.hpp#L105)

Return immutable authored presentation defaults.

<a name="classatlas_1_1ui__content_1_1instance_1a34dabba9b1f178ae9be8c602880ca4de"></a>

### `find`

```cpp
ui::element_handle atlas::ui_content::instance::find(std::string_view id) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/instance.hpp#L107)

Resolve a live authored ID.

<a name="classatlas_1_1ui__content_1_1instance_1a135368f7c1cb390a3564144b110843d7"></a>

### `find`

```cpp
ui::element_handle atlas::ui_content::instance::find(const entry_ticket &entry, std::string_view id) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/instance.hpp#L108)

Scoped descendant.

<a name="classatlas_1_1ui__content_1_1instance_1ad95b08b20769745759ae2b0e0f80218d"></a>

### `generated`

```cpp
generation_session & atlas::ui_content::instance::generated()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/instance.hpp#L110)

Borrow the owner realization session.

<a name="classatlas_1_1ui__content_1_1instance_1a08291f0716d5b2acc6c9665f132cd89d"></a>

### `generated_revision`

```cpp
std::uint64_t atlas::ui_content::instance::generated_revision() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/instance.hpp#L112)

Successful publication revision, or zero without generation.

<a name="classatlas_1_1ui__content_1_1instance_1a3ad771fcc430d545f73fc8a85aa52dde"></a>

### `generation_host`

```cpp
std::size_t atlas::ui_content::instance::generation_host(std::string_view id) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/instance.hpp#L113)

Resolve an authored generated host.

<a name="classatlas_1_1ui__content_1_1instance_1a99f6459fb37c0dadbde0762e9b19600f"></a>

### `synchronize_generated`

```cpp
void atlas::ui_content::instance::synchronize_generated(const std::stop_token &cancellation={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/instance.hpp#L114)

Between input/command frames.

<a name="classatlas_1_1ui__content_1_1instance_1a4c528e8de30b284c509651dbcd97104f"></a>

### `restore_generated_focus`

```cpp
void atlas::ui_content::instance::restore_generated_focus()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/instance.hpp#L116)

After input begin_frame, before routing.

<a name="classatlas_1_1ui__content_1_1instance_1a7621f7a54cd2df953f8077dae1d773f2"></a>

### `measure_generated`

```cpp
bool atlas::ui_content::instance::measure_generated(const ui::layout_snapshot &geometry)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/instance.hpp#L118)

Measure virtual scroll viewports between frames; return whether realization changed.

<a name="classatlas_1_1ui__content_1_1instance_1a4d0185eb8e95506cfc1c0c2312e7d53f"></a>

### `model`

```cpp
mvvm::view_model & atlas::ui_content::instance::model(const entry_ticket &entry, std::string_view context)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/instance.hpp#L119)

Entry-local model.

<a name="classatlas_1_1ui__content_1_1instance_1afcb98fd6a1c03929d6ec836acbb2bbe9"></a>

### `write_back`

```cpp
void atlas::ui_content::instance::write_back(const entry_ticket &entry, std::string_view id, ui::property property, ui::property_value value)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/instance.hpp#L121)

Generation-checked item/local reverse demand.

<a name="classatlas_1_1ui__content_1_1instance_1aa81a5f0a87ab04a7fab4d08fc0fe1cf5"></a>

### `authored_id`

```cpp
std::string atlas::ui_content::instance::authored_id(ui::element_handle element) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/instance.hpp#L124)

Resolve a live focus handle to a durable ID for reconstructing a view.

<a name="classatlas_1_1ui__content_1_1instance_1a777b4b70191f0d3a32e0ae24a737c029"></a>

### `texture`

```cpp
std::optional< assets::asset_ref > atlas::ui_content::instance::texture(std::string_view id) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/instance.hpp#L126)

Image ref.

<a name="classatlas_1_1ui__content_1_1instance_1a366fad2c4a73ccc917854fc4d27f9f29"></a>

### `texture`

```cpp
std::optional< assets::asset_ref > atlas::ui_content::instance::texture(const entry_ticket &entry, std::string_view id) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/instance.hpp#L127)

Scoped image ref.

<a name="classatlas_1_1ui__content_1_1instance_1ac9cfb510c3c60e59b8c67b7af84070e0"></a>

### `entry_elements`

```cpp
std::span< const element > atlas::ui_content::instance::entry_elements(const entry_ticket &entry) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/instance.hpp#L129)

Immutable template metadata for host presentation.

<a name="classatlas_1_1ui__content_1_1instance_1a110d37b6bf1989cd61b5101855752ba9"></a>

### `accepts_texture`

```cpp
bool atlas::ui_content::instance::accepts_texture(const entry_ticket &entry, std::string_view id, streaming::read_stamp stamp, const streaming::catalog_streamer &active) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/instance.hpp#L131)

Validate ticket, target asset and exact mount before owner application.

<a name="classatlas_1_1ui__content_1_1instance_1a6bdfa3baa2e6d0e2c090b77654e6714b"></a>

### `material_shaders`

```cpp
std::span< const material_shader_source > atlas::ui_content::instance::material_shaders() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/instance.hpp#L136)

Borrow custom source for graphics-coordinator registration.

<a name="classatlas_1_1ui__content_1_1instance_1ad3907f11ab6f2807fb6ae97d303adaf7"></a>

### `materials_current`

```cpp
bool atlas::ui_content::instance::materials_current(const streaming::catalog_streamer &storage) const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/instance.hpp#L138)

Test material, template, shader and image dependency stamps against the active mount.

<a name="classatlas_1_1ui__content_1_1instance_1ab573ead10aafad833b617ead56d51423"></a>

### `model`

```cpp
mvvm::view_model & atlas::ui_content::instance::model(std::string_view context)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/instance.hpp#L139)

Borrow a live model.

<a name="classatlas_1_1ui__content_1_1instance_1ae33d3a02b39b8413c308d4ed95fb8d5d"></a>

### `tree`

```cpp
ui::element_tree & atlas::ui_content::instance::tree()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/instance.hpp#L140)

Borrow owner-affine UI state.

<a name="classatlas_1_1ui__content_1_1instance_1ab76217aa51490966565fa6859aa7cd0f"></a>

### `input`

```cpp
ui::input_session & atlas::ui_content::instance::input()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/instance.hpp#L141)

Borrow owner-affine routing.

<a name="classatlas_1_1ui__content_1_1instance_1a63fbfc968b224e676e28a5f232b9a739"></a>

### `scripts`

```cpp
scripting::domain & atlas::ui_content::instance::scripts()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/instance.hpp#L142)

Borrow the single UI domain.

<a name="classatlas_1_1ui__content_1_1instance_1ad5660f1bafd076158300a34aef20646b"></a>

### `event_bindings`

```cpp
std::span< const event_action > atlas::ui_content::instance::event_bindings() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/instance.hpp#L144)

Immutable semantic bindings retained for one-time host validation and resolution.

<a name="classatlas_1_1ui__content_1_1instance_1a80081c6ee11712fde3dc14421192bb0b"></a>

### `begin_models`

```cpp
void atlas::ui_content::instance::begin_models(std::uint64_t frame)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/instance.hpp#L145)

Begin matching model and Lua frames before input.

<a name="classatlas_1_1ui__content_1_1instance_1aadf9c98699d5a26c3f0e7b3e73180baf"></a>

### `synchronize`

```cpp
void atlas::ui_content::instance::synchronize()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/instance.hpp#L146)

Flush models, apply Lua subscription edits and queue property writes.

<a name="classatlas_1_1ui__content_1_1instance_1a050475a209702f2d036ee40c3f76bf91"></a>

### `refresh_palette`

```cpp
void atlas::ui_content::instance::refresh_palette()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/instance.hpp#L147)

Owner paint-only publication, independent of model/input phases.

<a name="classatlas_1_1ui__content_1_1instance_1a1ba4d8f48664dda00c52bebde39f1a66"></a>

### `play_animation`

```cpp
void atlas::ui_content::instance::play_animation(animation_clip clip, animation_repeat repeat=animation_repeat::once)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/instance.hpp#L149)

Replace playback after validating a clip against live targets and binding ownership.

<a name="classatlas_1_1ui__content_1_1instance_1a413a4244d72ef1f347af48ca33264c82"></a>

### `stop_animation`

```cpp
void atlas::ui_content::instance::stop_animation()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/instance.hpp#L150)

Retire playback and completion, holding already applied values.

<a name="classatlas_1_1ui__content_1_1instance_1a2756346bf0cde24582b53770d5704278"></a>

### `advance_animation`

```cpp
void atlas::ui_content::instance::advance_animation(animation_time elapsed)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/instance.hpp#L151)

Advance time without opening a UI frame.

<a name="classatlas_1_1ui__content_1_1instance_1a03ea8f50930fdecf3f5bb22577ae3d1a"></a>

### `seek_animation`

```cpp
void atlas::ui_content::instance::seek_animation(animation_time position)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/instance.hpp#L153)

Position the clock without signaling completion.

<a name="classatlas_1_1ui__content_1_1instance_1a92e62cee5e45ec89654c9b6128ecb168"></a>

### `animation_position`

```cpp
std::optional< animation_time > atlas::ui_content::instance::animation_position() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/instance.hpp#L154)

Current clip time.

<a name="classatlas_1_1ui__content_1_1instance_1afa097c521a324e567df5f4eb03ddb15f"></a>

### `take_animation_completion`

```cpp
bool atlas::ui_content::instance::take_animation_completion()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/instance.hpp#L155)

Consume the pending one-shot completion.

<a name="classatlas_1_1ui__content_1_1instance_1ae52bd6c5b6e32238fe95b483f6a4d964"></a>

### `publish_animation`

```cpp
void atlas::ui_content::instance::publish_animation()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/instance.hpp#L157)

Queue a dirty sample after other frame producers and before sealing UI commands.

<a name="classatlas_1_1ui__content_1_1instance_1a243791dd5f3e260f3f584b084c11e573"></a>

### `start_animation`

```cpp
animation_handle atlas::ui_content::instance::start_animation(animation_clip clip, animation_options options={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/instance.hpp#L159)

Start a bounded concurrent clip with optional delay, subrange and composition.

<a name="classatlas_1_1ui__content_1_1instance_1a3a861eec4b796238f59e7da7c8e758da"></a>

### `register_animation`

```cpp
void atlas::ui_content::instance::register_animation(std::string name, animation_clip clip)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/instance.hpp#L161)

Store a reusable clip.

<a name="classatlas_1_1ui__content_1_1instance_1a6bf23264163505a044b6ef4e4e4315ec"></a>

### `start_named_animation`

```cpp
animation_handle atlas::ui_content::instance::start_named_animation(std::string_view name, animation_options options={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/instance.hpp#L163)

Start a registered clip.

<a name="classatlas_1_1ui__content_1_1instance_1a19fe80695730b4e6d66872f38fb9c31d"></a>

### `start_named_animation`

```cpp
animation_handle atlas::ui_content::instance::start_named_animation(const entry_ticket &entry, std::string_view name, animation_options options={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/instance.hpp#L166)

Start a reusable clip on one generation-checked widget placement.

<a name="classatlas_1_1ui__content_1_1instance_1a4d53b3cefac53bcdb8d36f7dac69eb9b"></a>

### `start_animation_group`

```cpp
std::vector< animation_handle > atlas::ui_content::instance::start_animation_group(std::span< const animation_group_entry > group, animation_group_order order=animation_group_order::parallel)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/instance.hpp#L171)

Start a group transactionally. Sequential entries play once at normal rate.

<a name="classatlas_1_1ui__content_1_1instance_1aa1862b7f6fc4bd088d60adc365091457"></a>

### `tween_animation`

```cpp
animation_handle atlas::ui_content::instance::tween_animation(std::string_view element, ui::property field, float value, animation_time duration)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/instance.hpp#L174)

Retarget an exclusive scalar from its last committed pose.

<a name="classatlas_1_1ui__content_1_1instance_1ad3a6e83c02a9ab6a3b245d689b59fbd4"></a>

### `pause_animation`

```cpp
void atlas::ui_content::instance::pause_animation(animation_handle player, bool paused)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/instance.hpp#L176)

Freeze or resume its clock.

<a name="classatlas_1_1ui__content_1_1instance_1ae7da6d2bbf2eda14342b2447637934ee"></a>

### `reverse_animation`

```cpp
void atlas::ui_content::instance::reverse_animation(animation_handle player)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/instance.hpp#L177)

Change direction without changing pose.

<a name="classatlas_1_1ui__content_1_1instance_1a845b197aa7d513b4cb26a70926633634"></a>

### `seek_animation`

```cpp
void atlas::ui_content::instance::seek_animation(animation_handle player, animation_time position)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/instance.hpp#L178)

Scrub silently.

<a name="classatlas_1_1ui__content_1_1instance_1a068961d1c6a445c09e49dce3601b2270"></a>

### `animation_position`

```cpp
std::optional< animation_time > atlas::ui_content::instance::animation_position(animation_handle player) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/instance.hpp#L180)

Read the clip clock until the terminal sample is published.

<a name="classatlas_1_1ui__content_1_1instance_1a5d83f0ebd6178e121c6c95a943b7db1a"></a>

### `animation_value`

```cpp
ui::property_value atlas::ui_content::instance::animation_value(std::string_view element, ui::property field)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/instance.hpp#L182)

Validate a scalar channel and read its current value, including automatic size.

<a name="classatlas_1_1ui__content_1_1instance_1a9f8e08db70062c9f46f7632f81dcb466"></a>

### `cancel_animation`

```cpp
void atlas::ui_content::instance::cancel_animation(animation_handle player)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/instance.hpp#L183)

Retire the handle and publish hold/restore.

<a name="classatlas_1_1ui__content_1_1instance_1acd8f8b936a453407748d737d3f27264c"></a>

### `set_animation_weight`

```cpp
void atlas::ui_content::instance::set_animation_weight(animation_handle player, float weight)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/instance.hpp#L184)

Adjust a layer blend.

<a name="classatlas_1_1ui__content_1_1instance_1a4f877023b392e4aa6be631afd927c3f4"></a>

### `bind_animation_action`

```cpp
void atlas::ui_content::instance::bind_animation_action(animation_action_route route, animation_clip clip, animation_options options={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/instance.hpp#L186)

Subscribe a reusable clip to an MVVM action. Resolve names during registration.

<a name="classatlas_1_1ui__content_1_1instance_1a9411438a86fe147fee7eb37e77840d23"></a>

### `register_animation_states`

```cpp
void atlas::ui_content::instance::register_animation_states(std::string name, std::vector< animation_channel > channels, std::vector< animation_pose > poses, animation_transition transition)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/instance.hpp#L190)

Resolve a group of exclusive numeric channels once. Registration leaves the pose intact.

<a name="classatlas_1_1ui__content_1_1instance_1a7b8d454436a6ce0273aa018e1540f29e"></a>

### `set_animation_state`

```cpp
void atlas::ui_content::instance::set_animation_state(animation_state_target target)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/instance.hpp#L194)

Cross-fade to a named pose from the currently committed values.

<a name="classatlas_1_1ui__content_1_1instance_1a46eda63becf9a27317ae77cdafb5b348"></a>

### `bind_animation_state`

```cpp
void atlas::ui_content::instance::bind_animation_state(animation_action_route route, animation_state_target target)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/instance.hpp#L196)

Use an authored input or Lua-driven ViewModel action to select a named pose.

<a name="classatlas_1_1ui__content_1_1instance_1acd2f33544b1347843f105f25aefa85c5"></a>

### `set_reduced_motion`

```cpp
void atlas::ui_content::instance::set_reduced_motion(bool enabled)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/instance.hpp#L197)

Finish finite clips early; freeze decorative loops.

<a name="classatlas_1_1ui__content_1_1instance_1a435647346fe894568d3e6439463c27ad"></a>

### `take_animation_events`

```cpp
std::vector< animation_event > atlas::ui_content::instance::take_animation_events()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/instance.hpp#L199)

Drain owner notifications.

<a name="classatlas_1_1ui__content_1_1instance_1ad307cc8a5ac38737d3d252c30bfa7e00"></a>

### `dispatch_animation_events`

```cpp
void atlas::ui_content::instance::dispatch_animation_events()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/instance.hpp#L200)

Deliver authored markers in the active owner frame.

<a name="classatlas_1_1ui__content_1_1instance_1a2265c009217ca4789a00f1c04d442d2a"></a>

### `write_back`

```cpp
void atlas::ui_content::instance::write_back(std::string_view id, ui::property property, ui::property_value value)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/087c8b43b81cce7a74fc353d43fc7b10bd9fcbc5/libs/ui_content/include/atlas/ui_content/instance.hpp#L202)

Queue the explicit reverse write for an authored two-way binding.

