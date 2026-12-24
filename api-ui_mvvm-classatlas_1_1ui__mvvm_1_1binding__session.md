# atlas::ui_mvvm::binding_session

[Library index](library-ui_mvvm)

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/ui_mvvm/include/atlas/ui_mvvm/binding_session.hpp#L40)

Own subscriptions, borrow a live owner tree and publish into its command stream.

## Public Func

<a name="classatlas_1_1ui__mvvm_1_1binding__session_1a6a6d59a19a2fe110668b7cf3760af51b"></a>

### `binding_session`

```cpp
atlas::ui_mvvm::binding_session::binding_session(ui::element_tree &tree, std::shared_ptr< mvvm::view_model > model, std::uint64_t producer, binding_limits limits={}, std::shared_ptr< std::pmr::memory_resource > memory={}, diagnostics::services destinations={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/ui_mvvm/include/atlas/ui_mvvm/binding_session.hpp#L44)

Borrow a live tree and retain an independent model.

Producer is a caller-reserved nonzero command identity; tree must outlive this adapter.

<a name="classatlas_1_1ui__mvvm_1_1binding__session_1a39481814c1dd46957dc15b34f12c56c4"></a>

### `~binding_session`

```cpp
atlas::ui_mvvm::binding_session::~binding_session()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/ui_mvvm/include/atlas/ui_mvvm/binding_session.hpp#L49)

Owner-only cleanup releases model subscriptions without callbacks.

<a name="classatlas_1_1ui__mvvm_1_1binding__session_1afe872b2cfd640dabb0934b9c304f62f3"></a>

### `binding_session`

```cpp
atlas::ui_mvvm::binding_session::binding_session(const binding_session &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/ui_mvvm/include/atlas/ui_mvvm/binding_session.hpp#L51)

Borrow a live tree and retain an independent model.

One serial adapter owner.

<a name="classatlas_1_1ui__mvvm_1_1binding__session_1ad406e1979c20ce5c7659b2f20e2f82ad"></a>

### `operator=`

```cpp
binding_session & atlas::ui_mvvm::binding_session::operator=(const binding_session &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/ui_mvvm/include/atlas/ui_mvvm/binding_session.hpp#L53)

Never alias mutable subscriptions.

<a name="classatlas_1_1ui__mvvm_1_1binding__session_1a07b8f68d7538ccf0b19e372812de39f5"></a>

### `bind`

```cpp
binding_handle atlas::ui_mvvm::binding_session::bind(ui::element_handle target, const binding_definition &definition)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/ui_mvvm/include/atlas/ui_mvvm/binding_session.hpp#L55)

Compile a data-authored field/property binding once.

Validate type/defaults and compile the name once; duplicate target properties are errors.

<a name="classatlas_1_1ui__mvvm_1_1binding__session_1a7055009e429b5b991695bd30da3b53b0"></a>

### `unbind`

```cpp
void atlas::ui_mvvm::binding_session::unbind(binding_handle token)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/ui_mvvm/include/atlas/ui_mvvm/binding_session.hpp#L57)

Idempotent token retirement on the owner.

<a name="classatlas_1_1ui__mvvm_1_1binding__session_1a40bf523d6dd7d68269262a919328d514"></a>

### `try_publish`

```cpp
ui::command_capacity atlas::ui_mvvm::binding_session::try_publish()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/ui_mvvm/include/atlas/ui_mvvm/binding_session.hpp#L60)

Defer dirty writes together on capacity pressure. Conversion and owner errors still propagate.

<a name="classatlas_1_1ui__mvvm_1_1binding__session_1ae7625a009694276569b352158f3a9cc6"></a>

### `publish`

```cpp
void atlas::ui_mvvm::binding_session::publish()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/ui_mvvm/include/atlas/ui_mvvm/binding_session.hpp#L61)

Preflight dirty live targets, then enqueue commands in an open UI frame.

<a name="classatlas_1_1ui__mvvm_1_1binding__session_1a09f3daef310f6f89156bb4ee4ef38369"></a>

### `write_back`

```cpp
void atlas::ui_mvvm::binding_session::write_back(binding_handle token, ui::property_value value)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/8f029e34cb9df6e669b0c83cef6f91ea03ba0b7d/libs/ui_mvvm/include/atlas/ui_mvvm/binding_session.hpp#L62)

Explicit reverse demand.

