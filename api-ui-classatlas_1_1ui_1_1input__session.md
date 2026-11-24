# atlas::ui::input_session

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/ui/include/atlas/ui/input_session.hpp#L153)

No private pool, blocking worker or callbacks from jobs into mutable session state.

## Friend

<a name="classatlas_1_1ui_1_1input__session_1a00336be24cb49095913574e296f99392"></a>

### `detail::input_edit`

```cpp
friend class detail::input_edit
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/ui/include/atlas/ui/input_session.hpp#L193)

Prepare recycling without publishing partial handlers.

## Public Func

<a name="classatlas_1_1ui_1_1input__session_1a87e12f021e31ca9fa72e34eeaa55d6af"></a>

### `input_session`

```cpp
atlas::ui::input_session::input_session(element_tree &tree, input_limits limits={}, std::shared_ptr< std::pmr::memory_resource > memory={}, diagnostics::services destinations={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/ui/include/atlas/ui/input_session.hpp#L156)

Borrow a live owner tree.

<a name="classatlas_1_1ui_1_1input__session_1ae3d29ddcafb5e7520f2a373061633c37"></a>

### `~input_session`

```cpp
atlas::ui::input_session::~input_session()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/ui/include/atlas/ui/input_session.hpp#L159)

Owner-only, no implicit callbacks; explicit shutdown delivers cleanup.

<a name="classatlas_1_1ui_1_1input__session_1ab5a818b9018d347d7a47b0a032106cfe"></a>

### `input_session`

```cpp
atlas::ui::input_session::input_session(const input_session &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/ui/include/atlas/ui/input_session.hpp#L160)

One serial interaction owner.

<a name="classatlas_1_1ui_1_1input__session_1a6dbc2bddf6e8e0eccc05d810296fec75"></a>

### `operator=`

```cpp
input_session & atlas::ui::input_session::operator=(const input_session &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/ui/include/atlas/ui/input_session.hpp#L161)

Never alias mutable state.

<a name="classatlas_1_1ui_1_1input__session_1a939ab7a56ebf1d8e3690b31ecc1d174f"></a>

### `bind`

```cpp
void atlas::ui::input_session::bind(element_handle target, std::shared_ptr< input_handler > handler, interaction_options options={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/ui/include/atlas/ui/input_session.hpp#L162)

Between frames; retain handler ownership.

<a name="classatlas_1_1ui_1_1input__session_1a74167056eb2452690d92a03403b4d1f6"></a>

### `configure`

```cpp
void atlas::ui::input_session::configure(element_handle target, interaction_options options)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/ui/include/atlas/ui/input_session.hpp#L164)

Between frames only.

<a name="classatlas_1_1ui_1_1input__session_1a5ae97dcb707f5ffacefbe7969f9585ce"></a>

### `configure_scroll_navigation`

```cpp
void atlas::ui::input_session::configure_scroll_navigation(scroll_navigation_actions actions)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/ui/include/atlas/ui/input_session.hpp#L165)

Between-frame semantic input mappings.

<a name="classatlas_1_1ui_1_1input__session_1a9f0a35566467479079b4e929d2a38bc7"></a>

### `unbind`

```cpp
void atlas::ui::input_session::unbind(element_handle target)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/ui/include/atlas/ui/input_session.hpp#L167)

Retire at next begin-frame, with disable/end cleanup.

<a name="classatlas_1_1ui_1_1input__session_1afb316d3ac364d88f6c4d375fd177738a"></a>

### `begin_frame`

```cpp
void atlas::ui::input_session::begin_frame(std::uint64_t frame, const element_snapshot &source, const layout_snapshot &geometry, float delta_seconds=0)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/ui/include/atlas/ui/input_session.hpp#L169)

Prepare matching geometry, begin commands, then start/enable registered handlers.

Prepare matching geometry, begin the tree's command frame, then start/enable handlers.

<a name="classatlas_1_1ui_1_1input__session_1a554c3a869447ef312cf97d057edc36db"></a>

### `process`

```cpp
void atlas::ui::input_session::process(std::span< const input_event > events)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/ui/include/atlas/ui/input_session.hpp#L172)

Exactly once, before tick.

<a name="classatlas_1_1ui_1_1input__session_1aad87740246f8766e5cb9bcc2404232f5"></a>

### `process_more`

```cpp
void atlas::ui::input_session::process_more(std::span< const input_event > events)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/ui/include/atlas/ui/input_session.hpp#L174)

Append routed packets before tick, sharing the original frame/event budget.

<a name="classatlas_1_1ui_1_1input__session_1a257dbaac03b034c2932a8ec789f18867"></a>

### `tick`

```cpp
void atlas::ui::input_session::tick()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/ui/include/atlas/ui/input_session.hpp#L175)

Broadcast after input; callers can join work between serial stages.

<a name="classatlas_1_1ui_1_1input__session_1a17b976502fbdaf7a544b39f99c8a422b"></a>

### `late_tick`

```cpp
void atlas::ui::input_session::late_tick()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/ui/include/atlas/ui/input_session.hpp#L176)

Broadcast after tick and any caller-owned sync point.

<a name="classatlas_1_1ui_1_1input__session_1a91cdae346c1331e282159dc7db9bc3f3"></a>

### `end_frame`

```cpp
void atlas::ui::input_session::end_frame()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/ui/include/atlas/ui/input_session.hpp#L177)

Broadcast after late tick; caller seals/applies remaining commands.

<a name="classatlas_1_1ui_1_1input__session_1a4c27acc095e2046f5046f93a7485eb5a"></a>

### `focus`

```cpp
void atlas::ui::input_session::focus(element_handle target)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/ui/include/atlas/ui/input_session.hpp#L178)

During an open frame; empty clears focus.

<a name="classatlas_1_1ui_1_1input__session_1a90dbbb3cb19bf097814da91967bb5f07"></a>

### `ensure_visible`

```cpp
void atlas::ui::input_session::ensure_visible(element_handle target)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/ui/include/atlas/ui/input_session.hpp#L179)

Queue immediate minimal reveal through scroll ancestors.

<a name="classatlas_1_1ui_1_1input__session_1af75d27b1ea8e865d41ac443bbeb997aa"></a>

### `scroll_by`

```cpp
void atlas::ui::input_session::scroll_by(element_handle viewport, layout_point delta)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/ui/include/atlas/ui/input_session.hpp#L181)

Queue logical-unit scrolling, including semantic gamepad actions.

<a name="classatlas_1_1ui_1_1input__session_1a348ceb0e01b4150e73efc7428107860c"></a>

### `can_focus`

```cpp
bool atlas::ui::input_session::can_focus(element_handle target) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/ui/include/atlas/ui/input_session.hpp#L184)

Check current input eligibility.

<a name="classatlas_1_1ui_1_1input__session_1a014916204396cf9cfe585b52626c5218"></a>

### `focused`

```cpp
element_handle atlas::ui::input_session::focused() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/ui/include/atlas/ui/input_session.hpp#L185)

Owner-only observation outside callbacks.

<a name="classatlas_1_1ui_1_1input__session_1a321aced05a4e0d57227721fcbfc53fb1"></a>

### `captured`

```cpp
element_handle atlas::ui::input_session::captured() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/ui/include/atlas/ui/input_session.hpp#L186)

Primary-pointer capture, or empty.

<a name="classatlas_1_1ui_1_1input__session_1aea225ae0950f23340e220c59ad1b982d"></a>

### `hovered`

```cpp
element_handle atlas::ui::input_session::hovered() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/ui/include/atlas/ui/input_session.hpp#L187)

Geometric hover, independent of capture.

<a name="classatlas_1_1ui_1_1input__session_1a00fc32dc05bb164fdf262b278700ddf3"></a>

### `hit_test`

```cpp
element_handle atlas::ui::input_session::hit_test(layout_point point) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/ui/include/atlas/ui/input_session.hpp#L188)

Half-open bounds and ancestor clips.

<a name="classatlas_1_1ui_1_1input__session_1a0408c86147b35d59d7a464c9f291ec01"></a>

### `shutdown`

```cpp
void atlas::ui::input_session::shutdown(std::uint64_t frame)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/ui/include/atlas/ui/input_session.hpp#L189)

New terminal command frame; disable/end exactly once.

<a name="classatlas_1_1ui_1_1input__session_1a5c544c870700965e3999ca10f17617eb"></a>

### `suspend`

```cpp
void atlas::ui::input_session::suspend(std::uint64_t frame)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/ui/include/atlas/ui/input_session.hpp#L190)

Release interaction and disable until the next frame.

<a name="classatlas_1_1ui_1_1input__session_1a2faedff99c2e850490f0778daa458f37"></a>

### `statistics`

```cpp
input_statistics atlas::ui::input_session::statistics() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/ui/include/atlas/ui/input_session.hpp#L191)

Serial owner observation.

