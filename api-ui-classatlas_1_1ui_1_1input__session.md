# atlas::ui::input_session

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/ui/include/atlas/ui/input_session.hpp#L172)

No private pool, blocking worker or callbacks from jobs into mutable session state.

## Friend

<a name="classatlas_1_1ui_1_1input__session_1a00336be24cb49095913574e296f99392"></a>

### `detail::input_edit`

```cpp
friend class detail::input_edit
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/ui/include/atlas/ui/input_session.hpp#L243)

Prepare recycling without publishing partial handlers.

## Public Func

<a name="classatlas_1_1ui_1_1input__session_1a87e12f021e31ca9fa72e34eeaa55d6af"></a>

### `input_session`

```cpp
atlas::ui::input_session::input_session(element_tree &tree, input_limits limits={}, std::shared_ptr< std::pmr::memory_resource > memory={}, diagnostics::services destinations={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/ui/include/atlas/ui/input_session.hpp#L175)

Borrow a live owner tree.

<a name="classatlas_1_1ui_1_1input__session_1ae3d29ddcafb5e7520f2a373061633c37"></a>

### `~input_session`

```cpp
atlas::ui::input_session::~input_session()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/ui/include/atlas/ui/input_session.hpp#L178)

Owner-only, no implicit callbacks; explicit shutdown delivers cleanup.

<a name="classatlas_1_1ui_1_1input__session_1ab5a818b9018d347d7a47b0a032106cfe"></a>

### `input_session`

```cpp
atlas::ui::input_session::input_session(const input_session &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/ui/include/atlas/ui/input_session.hpp#L179)

One serial interaction owner.

<a name="classatlas_1_1ui_1_1input__session_1a6dbc2bddf6e8e0eccc05d810296fec75"></a>

### `operator=`

```cpp
input_session & atlas::ui::input_session::operator=(const input_session &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/ui/include/atlas/ui/input_session.hpp#L180)

Never alias mutable state.

<a name="classatlas_1_1ui_1_1input__session_1a939ab7a56ebf1d8e3690b31ecc1d174f"></a>

### `bind`

```cpp
void atlas::ui::input_session::bind(element_handle target, std::shared_ptr< input_handler > handler, interaction_options options={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/ui/include/atlas/ui/input_session.hpp#L181)

Between frames; retain handler ownership.

<a name="classatlas_1_1ui_1_1input__session_1a74167056eb2452690d92a03403b4d1f6"></a>

### `configure`

```cpp
void atlas::ui::input_session::configure(element_handle target, interaction_options options)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/ui/include/atlas/ui/input_session.hpp#L183)

Between frames only.

<a name="classatlas_1_1ui_1_1input__session_1a5ae97dcb707f5ffacefbe7969f9585ce"></a>

### `configure_scroll_navigation`

```cpp
void atlas::ui::input_session::configure_scroll_navigation(scroll_navigation_actions actions)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/ui/include/atlas/ui/input_session.hpp#L184)

Between-frame semantic input mappings.

<a name="classatlas_1_1ui_1_1input__session_1a557b49142a8612f0cdc8bb7f008744c1"></a>

### `configure_navigation`

```cpp
void atlas::ui::input_session::configure_navigation(focus_navigation_actions actions={}, bool keyboard=true)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/ui/include/atlas/ui/input_session.hpp#L187)

Configure optional keyboard and global semantic navigation between frames.

Opt into keys and/or globally mapped semantic focus requests between frames.

<a name="classatlas_1_1ui_1_1input__session_1a62262ee75371fb9debced94970af19f4"></a>

### `configure_keyboard_activation`

```cpp
void atlas::ui::input_session::configure_keyboard_activation(bool enabled=true)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/ui/include/atlas/ui/input_session.hpp#L189)

Opt-in Enter/Space release policy.

<a name="classatlas_1_1ui_1_1input__session_1a6e25d47a24d1f125b0f3d11461f06ab7"></a>

### `configure_navigation`

```cpp
void atlas::ui::input_session::configure_navigation(element_handle target, const focus_navigation_options &options)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/ui/include/atlas/ui/input_session.hpp#L191)

Set sparse explicit/blocked destinations and ordered traversal metadata.

Set sparse explicit destinations, blocked directions and ordered focus policy.


Configure a search group and optional group-targeted semantic actions.

<a name="classatlas_1_1ui_1_1input__session_1a3ab842b5a5ffc3482441aa04b2b3cb96"></a>

### `configure_navigation_scope`

```cpp
void atlas::ui::input_session::configure_navigation_scope(element_handle root, focus_navigation_scope options={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/ui/include/atlas/ui/input_session.hpp#L194)

Configure a bounded group and optional independent next/previous actions.

<a name="classatlas_1_1ui_1_1input__session_1ac7ba58fbbdcb595946b3aa093850874e"></a>

### `reset_navigation_scope`

```cpp
void atlas::ui::input_session::reset_navigation_scope(element_handle root)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/ui/include/atlas/ui/input_session.hpp#L196)

Restore enclosing/root automatic policy.

<a name="classatlas_1_1ui_1_1input__session_1ac7767f101258bdd4edbe47318e40a025"></a>

### `navigate`

```cpp
bool atlas::ui::input_session::navigate(focus_direction direction, element_handle scope={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/ui/include/atlas/ui/input_session.hpp#L198)

Move focus during an open owner frame without synthesizing activation.

Move focus during an open frame; never synthesize activation.

<a name="classatlas_1_1ui_1_1input__session_1afc33c56fdf9435a4dccb918bbe4b6f11"></a>

### `configure_accessibility`

```cpp
void atlas::ui::input_session::configure_accessibility(element_handle target, accessible_element value)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/ui/include/atlas/ui/input_session.hpp#L200)

Between frames.

<a name="classatlas_1_1ui_1_1input__session_1a76f9c7565c8148ee26afb7fefb3ca0d9"></a>

### `reset_accessibility`

```cpp
void atlas::ui::input_session::reset_accessibility(element_handle target)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/ui/include/atlas/ui/input_session.hpp#L203)

Omit a decorative or no-longer-semantic node.

<a name="classatlas_1_1ui_1_1input__session_1a2373be814ec8ff887a159621196c722a"></a>

### `accessibility_nodes`

```cpp
std::vector< accessibility::node > atlas::ui::input_session::accessibility_nodes(accessibility_view view={}, const accessible_text &resolve={}) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/ui/include/atlas/ui/input_session.hpp#L205)

Owner capture.

<a name="classatlas_1_1ui_1_1input__session_1a2c2e062fb257084e383beaf786f6c559"></a>

### `process_accessibility`

```cpp
void atlas::ui::input_session::process_accessibility(std::span< const accessibility::request > requests, element_handle modal_root={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/ui/include/atlas/ui/input_session.hpp#L207)

Open input phase.

<a name="classatlas_1_1ui_1_1input__session_1a13a039d141af9ec7744bbcc89245a80d"></a>

### `configure_drag_source`

```cpp
void atlas::ui::input_session::configure_drag_source(element_handle target, drag_source_options options)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/ui/include/atlas/ui/input_session.hpp#L209)

Between frames.

<a name="classatlas_1_1ui_1_1input__session_1a3cce6fd7f06c29b548340b14d7743ae7"></a>

### `configure_drop_target`

```cpp
void atlas::ui::input_session::configure_drop_target(element_handle target, drop_target_options options)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/ui/include/atlas/ui/input_session.hpp#L211)

Between frames.

<a name="classatlas_1_1ui_1_1input__session_1aaa42cef5f43c552c094a007c1699f928"></a>

### `reset_drag_source`

```cpp
void atlas::ui::input_session::reset_drag_source(element_handle target)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/ui/include/atlas/ui/input_session.hpp#L213)

Remove a source at a boundary.

<a name="classatlas_1_1ui_1_1input__session_1a5c1a3b5903430d4a1c8d2d4acb369c32"></a>

### `reset_drop_target`

```cpp
void atlas::ui::input_session::reset_drop_target(element_handle target)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/ui/include/atlas/ui/input_session.hpp#L214)

Remove a destination at a boundary.

<a name="classatlas_1_1ui_1_1input__session_1a9f0a35566467479079b4e929d2a38bc7"></a>

### `unbind`

```cpp
void atlas::ui::input_session::unbind(element_handle target)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/ui/include/atlas/ui/input_session.hpp#L215)

Retire at next begin-frame, with disable/end cleanup.

<a name="classatlas_1_1ui_1_1input__session_1afb316d3ac364d88f6c4d375fd177738a"></a>

### `begin_frame`

```cpp
void atlas::ui::input_session::begin_frame(std::uint64_t frame, const element_snapshot &source, const layout_snapshot &geometry, float delta_seconds=0)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/ui/include/atlas/ui/input_session.hpp#L217)

Prepare matching geometry, begin commands, then start/enable registered handlers.

Prepare matching geometry, begin the tree's command frame, then start/enable handlers.

<a name="classatlas_1_1ui_1_1input__session_1a554c3a869447ef312cf97d057edc36db"></a>

### `process`

```cpp
void atlas::ui::input_session::process(std::span< const input_event > events)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/ui/include/atlas/ui/input_session.hpp#L220)

Exactly once, before tick.

<a name="classatlas_1_1ui_1_1input__session_1aad87740246f8766e5cb9bcc2404232f5"></a>

### `process_more`

```cpp
void atlas::ui::input_session::process_more(std::span< const input_event > events)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/ui/include/atlas/ui/input_session.hpp#L222)

Append routed packets before tick, sharing the original frame/event budget.

<a name="classatlas_1_1ui_1_1input__session_1a257dbaac03b034c2932a8ec789f18867"></a>

### `tick`

```cpp
void atlas::ui::input_session::tick()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/ui/include/atlas/ui/input_session.hpp#L223)

Broadcast after input; callers can join work between serial stages.

<a name="classatlas_1_1ui_1_1input__session_1a17b976502fbdaf7a544b39f99c8a422b"></a>

### `late_tick`

```cpp
void atlas::ui::input_session::late_tick()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/ui/include/atlas/ui/input_session.hpp#L224)

Broadcast after tick and any caller-owned sync point.

<a name="classatlas_1_1ui_1_1input__session_1a91cdae346c1331e282159dc7db9bc3f3"></a>

### `end_frame`

```cpp
void atlas::ui::input_session::end_frame()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/ui/include/atlas/ui/input_session.hpp#L225)

Broadcast after late tick; caller seals/applies remaining commands.

<a name="classatlas_1_1ui_1_1input__session_1a4c27acc095e2046f5046f93a7485eb5a"></a>

### `focus`

```cpp
void atlas::ui::input_session::focus(element_handle target)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/ui/include/atlas/ui/input_session.hpp#L226)

During an open frame; empty clears focus.

<a name="classatlas_1_1ui_1_1input__session_1a90dbbb3cb19bf097814da91967bb5f07"></a>

### `ensure_visible`

```cpp
void atlas::ui::input_session::ensure_visible(element_handle target)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/ui/include/atlas/ui/input_session.hpp#L227)

Queue immediate minimal reveal through scroll ancestors.

<a name="classatlas_1_1ui_1_1input__session_1af75d27b1ea8e865d41ac443bbeb997aa"></a>

### `scroll_by`

```cpp
void atlas::ui::input_session::scroll_by(element_handle viewport, layout_point delta)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/ui/include/atlas/ui/input_session.hpp#L229)

Queue logical-unit scrolling, including semantic gamepad actions.

<a name="classatlas_1_1ui_1_1input__session_1a348ceb0e01b4150e73efc7428107860c"></a>

### `can_focus`

```cpp
bool atlas::ui::input_session::can_focus(element_handle target) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/ui/include/atlas/ui/input_session.hpp#L232)

Check current input eligibility.

<a name="classatlas_1_1ui_1_1input__session_1a014916204396cf9cfe585b52626c5218"></a>

### `focused`

```cpp
element_handle atlas::ui::input_session::focused() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/ui/include/atlas/ui/input_session.hpp#L233)

Owner-only observation outside callbacks.

<a name="classatlas_1_1ui_1_1input__session_1a6dc1c1745c95bd7b0ab6647223535730"></a>

### `session_id`

```cpp
std::uint64_t atlas::ui::input_session::session_id() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/ui/include/atlas/ui/input_session.hpp#L234)

Stable tree namespace, independent of focus/slot reuse.

<a name="classatlas_1_1ui_1_1input__session_1a321aced05a4e0d57227721fcbfc53fb1"></a>

### `captured`

```cpp
element_handle atlas::ui::input_session::captured() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/ui/include/atlas/ui/input_session.hpp#L235)

Primary-pointer capture, or empty.

<a name="classatlas_1_1ui_1_1input__session_1aea225ae0950f23340e220c59ad1b982d"></a>

### `hovered`

```cpp
element_handle atlas::ui::input_session::hovered() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/ui/include/atlas/ui/input_session.hpp#L236)

Geometric hover, independent of capture.

<a name="classatlas_1_1ui_1_1input__session_1a00fc32dc05bb164fdf262b278700ddf3"></a>

### `hit_test`

```cpp
element_handle atlas::ui::input_session::hit_test(layout_point point) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/ui/include/atlas/ui/input_session.hpp#L237)

Half-open bounds and ancestor clips.

<a name="classatlas_1_1ui_1_1input__session_1a0408c86147b35d59d7a464c9f291ec01"></a>

### `shutdown`

```cpp
void atlas::ui::input_session::shutdown(std::uint64_t frame)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/ui/include/atlas/ui/input_session.hpp#L238)

New terminal command frame; disable/end exactly once.

<a name="classatlas_1_1ui_1_1input__session_1a5c544c870700965e3999ca10f17617eb"></a>

### `suspend`

```cpp
void atlas::ui::input_session::suspend(std::uint64_t frame)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/ui/include/atlas/ui/input_session.hpp#L239)

Release interaction and disable until the next frame.

<a name="classatlas_1_1ui_1_1input__session_1a2faedff99c2e850490f0778daa458f37"></a>

### `statistics`

```cpp
input_statistics atlas::ui::input_session::statistics() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/ui/include/atlas/ui/input_session.hpp#L240)

Serial owner observation.

