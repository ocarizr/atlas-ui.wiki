# atlas::ui::drag_drop_session

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/7835cb394208bcf116ec4aa66f5c896ce618cc91/libs/ui/include/atlas/ui/drag_drop.hpp#L157)

One owner-thread interaction domain, shared by panels in one native window.

## Public Func

<a name="classatlas_1_1ui_1_1drag__drop__session_1a8fd1b76a0cfef9d1601745e99d88feb1"></a>

### `drag_drop_session`

```cpp
atlas::ui::drag_drop_session::drag_drop_session(drag_limits limits={}, std::shared_ptr< std::pmr::memory_resource > memory={}, diagnostics::services sinks={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/7835cb394208bcf116ec4aa66f5c896ce618cc91/libs/ui/include/atlas/ui/drag_drop.hpp#L161)

Own one window interaction domain without a private pool or native dependencies.

No scheduler, native SDK or filesystem access.

<a name="classatlas_1_1ui_1_1drag__drop__session_1a65b22ea710044065b5d346d107460c34"></a>

### `~drag_drop_session`

```cpp
atlas::ui::drag_drop_session::~drag_drop_session()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/7835cb394208bcf116ec4aa66f5c896ce618cc91/libs/ui/include/atlas/ui/drag_drop.hpp#L165)

Release borrowed-frame guards and values; no implicit user callbacks.

<a name="classatlas_1_1ui_1_1drag__drop__session_1acc051cc4a2271f78d3a04119bc3d33cc"></a>

### `drag_drop_session`

```cpp
atlas::ui::drag_drop_session::drag_drop_session(const drag_drop_session &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/7835cb394208bcf116ec4aa66f5c896ce618cc91/libs/ui/include/atlas/ui/drag_drop.hpp#L166)

One native-window owner.

<a name="classatlas_1_1ui_1_1drag__drop__session_1ac49dce6189a5f825585481f4d2dc028d"></a>

### `operator=`

```cpp
drag_drop_session & atlas::ui::drag_drop_session::operator=(const drag_drop_session &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/7835cb394208bcf116ec4aa66f5c896ce618cc91/libs/ui/include/atlas/ui/drag_drop.hpp#L167)

Do not alias a domain.

<a name="classatlas_1_1ui_1_1drag__drop__session_1a9066205492cd2d7931ce203725184d5e"></a>

### `configure`

```cpp
void atlas::ui::drag_drop_session::configure(drag_actions actions={}, bool keyboard=true)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/7835cb394208bcf116ec4aa66f5c896ce618cc91/libs/ui/include/atlas/ui/drag_drop.hpp#L168)

Between domain frames.

<a name="classatlas_1_1ui_1_1drag__drop__session_1af3d02eaf47e2f5316206eb0e989ac0bd"></a>

### `begin_frame`

```cpp
void atlas::ui::drag_drop_session::begin_frame(std::uint64_t frame, std::span< input_session *const > views)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/7835cb394208bcf116ec4aa66f5c896ce618cc91/libs/ui/include/atlas/ui/drag_drop.hpp#L170)

Lease matching open input phases in explicit back-to-front window order.

All views must have opened and processed their initial input batch; back-to-front order.

<a name="classatlas_1_1ui_1_1drag__drop__session_1a58d55fa91d830952fb12119afe1a9ddc"></a>

### `process`

```cpp
bool atlas::ui::drag_drop_session::process(const input_event &event)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/7835cb394208bcf116ec4aa66f5c896ce618cc91/libs/ui/include/atlas/ui/drag_drop.hpp#L173)

True consumes drag input; false permits normal routing.

<a name="classatlas_1_1ui_1_1drag__drop__session_1ae97d16f544d01414213ced7ce33c1d71"></a>

### `lift`

```cpp
bool atlas::ui::drag_drop_session::lift(input_session &owner, element_handle source, drag_operation preferred=drag_operation::none)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/7835cb394208bcf116ec4aa66f5c896ce618cc91/libs/ui/include/atlas/ui/drag_drop.hpp#L175)

Explicit keyboard/semantic lift.

<a name="classatlas_1_1ui_1_1drag__drop__session_1a1d99ff9b31dde824f89cf76e40372156"></a>

### `next_target`

```cpp
void atlas::ui::drag_drop_session::next_target(bool previous=false)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/7835cb394208bcf116ec4aa66f5c896ce618cc91/libs/ui/include/atlas/ui/drag_drop.hpp#L177)

Deterministic cross-panel target selection.

<a name="classatlas_1_1ui_1_1drag__drop__session_1aec3d623612847cb4a3ceed78cbf4f8fe"></a>

### `pending_drop`

```cpp
std::optional< drop_request > atlas::ui::drag_drop_session::pending_drop() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/7835cb394208bcf116ec4aa66f5c896ce618cc91/libs/ui/include/atlas/ui/drag_drop.hpp#L179)

Owned request for the application transaction.

<a name="classatlas_1_1ui_1_1drag__drop__session_1a4c33bf6a507b3c8d55a4354d4a77ce61"></a>

### `can_commit`

```cpp
bool atlas::ui::drag_drop_session::can_commit(std::uint64_t transfer) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/7835cb394208bcf116ec4aa66f5c896ce618cc91/libs/ui/include/atlas/ui/drag_drop.hpp#L181)

Check immediately before the owner transaction.

<a name="classatlas_1_1ui_1_1drag__drop__session_1abce8cfcd7b25a54259010f10aed6d55e"></a>

### `resolve`

```cpp
void atlas::ui::drag_drop_session::resolve(std::uint64_t transfer, bool committed)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/7835cb394208bcf116ec4aa66f5c896ce618cc91/libs/ui/include/atlas/ui/drag_drop.hpp#L182)

Confirm only after atomic domain commit.

<a name="classatlas_1_1ui_1_1drag__drop__session_1ae1fc6f19241ab3009746cc4231100e3a"></a>

### `cancel`

```cpp
void atlas::ui::drag_drop_session::cancel(drag_cancel_reason reason=drag_cancel_reason::explicit_cancel)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/7835cb394208bcf116ec4aa66f5c896ce618cc91/libs/ui/include/atlas/ui/drag_drop.hpp#L185)

Open frame only.

<a name="classatlas_1_1ui_1_1drag__drop__session_1ad273240cd84563f3f89486e145f0442f"></a>

### `end_frame`

```cpp
void atlas::ui::drag_drop_session::end_frame()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/7835cb394208bcf116ec4aa66f5c896ce618cc91/libs/ui/include/atlas/ui/drag_drop.hpp#L186)

End borrowed view access before any participant closes its input frame.

<a name="classatlas_1_1ui_1_1drag__drop__session_1a37ec4f2ec2e3f361ba34d76d980ff9d5"></a>

### `feedback`

```cpp
drag_feedback atlas::ui::drag_drop_session::feedback() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/7835cb394208bcf116ec4aa66f5c896ce618cc91/libs/ui/include/atlas/ui/drag_drop.hpp#L187)

Owner-only observational feedback.

<a name="classatlas_1_1ui_1_1drag__drop__session_1a0195c3bc6b451c8484e4d414ede2dea6"></a>

### `offered_payload`

```cpp
drag_payload atlas::ui::drag_drop_session::offered_payload() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/7835cb394208bcf116ec4aa66f5c896ce618cc91/libs/ui/include/atlas/ui/drag_drop.hpp#L188)

Retain the active offer for pre-release presentation.

<a name="classatlas_1_1ui_1_1drag__drop__session_1ad88dc3251d36b1bf5fafb9aea2dcd9eb"></a>

### `completion`

```cpp
drag_completion atlas::ui::drag_drop_session::completion() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/7835cb394208bcf116ec4aa66f5c896ce618cc91/libs/ui/include/atlas/ui/drag_drop.hpp#L189)

Last committed/cancelled outcome.

