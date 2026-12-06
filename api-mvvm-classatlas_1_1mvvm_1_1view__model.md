# atlas::mvvm::view_model

[Library index](library-mvvm)

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/mvvm/include/atlas/mvvm/view_model.hpp#L84)

Reusable ViewModel instance; no UI, scripting VM, scheduler or storage ownership.

## Public Func

<a name="classatlas_1_1mvvm_1_1view__model_1aeeb2b74ab01b4e5f3554e310e7f140c5"></a>

### `view_model`

```cpp
atlas::mvvm::view_model::view_model(const schema &description, runtime_limits limits={}, std::shared_ptr< std::pmr::memory_resource > memory={}, const diagnostics::services &destinations={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/mvvm/include/atlas/mvvm/view_model.hpp#L88)

Allocate typed instance columns and reserve transport metadata.

Allocate typed storage and reserve bounded command/subscription metadata.

<a name="classatlas_1_1mvvm_1_1view__model_1a53519ca569723c3de1dcd64aaef82265"></a>

### `~view_model`

```cpp
atlas::mvvm::view_model::~view_model()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/mvvm/include/atlas/mvvm/view_model.hpp#L92)

Owner-only destruction outside dispatch; no implicit callbacks.

<a name="classatlas_1_1mvvm_1_1view__model_1a2f2237706a8e94a54213fdd47e3d486b"></a>

### `view_model`

```cpp
atlas::mvvm::view_model::view_model(const view_model &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/mvvm/include/atlas/mvvm/view_model.hpp#L93)

One mutable owner.

<a name="classatlas_1_1mvvm_1_1view__model_1a0c5b6dbf926c8e3e8826380bd749bb55"></a>

### `operator=`

```cpp
view_model & atlas::mvvm::view_model::operator=(const view_model &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/mvvm/include/atlas/mvvm/view_model.hpp#L94)

Share immutable schemas, not mutation.

<a name="classatlas_1_1mvvm_1_1view__model_1a9059873e5a11660d64376a671d73f7b5"></a>

### `description`

```cpp
const schema & atlas::mvvm::view_model::description() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/mvvm/include/atlas/mvvm/view_model.hpp#L95)

Owner observation, including inside callbacks.

<a name="classatlas_1_1mvvm_1_1view__model_1a96be463c512824bca788d6fb8e58123a"></a>

### `boolean`

```cpp
bool atlas::mvvm::view_model::boolean(field_handle slot) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/mvvm/include/atlas/mvvm/view_model.hpp#L96)

O(1) checked typed read.

<a name="classatlas_1_1mvvm_1_1view__model_1abc5b4ae79d560dfcdc788d8266053016"></a>

### `integer`

```cpp
std::int64_t atlas::mvvm::view_model::integer(field_handle slot) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/mvvm/include/atlas/mvvm/view_model.hpp#L97)

O(1) checked typed read.

<a name="classatlas_1_1mvvm_1_1view__model_1a5e3985227e6f9f130cffc883b67c16ff"></a>

### `number`

```cpp
double atlas::mvvm::view_model::number(field_handle slot) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/mvvm/include/atlas/mvvm/view_model.hpp#L98)

O(1) checked typed read.

<a name="classatlas_1_1mvvm_1_1view__model_1a1bacbfdf7d9447d8adcdca1a44b6f0f3"></a>

### `text`

```cpp
std::string_view atlas::mvvm::view_model::text(field_handle slot) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/mvvm/include/atlas/mvvm/view_model.hpp#L99)

Borrow until the next committed write.

<a name="classatlas_1_1mvvm_1_1view__model_1a9a3801b96f4b9dc268e8383ba1b63fc8"></a>

### `read`

```cpp
value atlas::mvvm::view_model::read(field_handle slot) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/mvvm/include/atlas/mvvm/view_model.hpp#L100)

Owned generic value; text copies may allocate.

<a name="classatlas_1_1mvvm_1_1view__model_1ae884f06ae4ea0b3f85a173001d7c3b47"></a>

### `begin_frame`

```cpp
void atlas::mvvm::view_model::begin_frame(std::uint64_t frame)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/mvvm/include/atlas/mvvm/view_model.hpp#L101)

Increasing identity; prior queue must be drained.

<a name="classatlas_1_1mvvm_1_1view__model_1ae49996adf8ee4193fed54390a1803fbc"></a>

### `set`

```cpp
void atlas::mvvm::view_model::set(field_handle slot, value data)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/mvvm/include/atlas/mvvm/view_model.hpp#L102)

Validate then queue; equal pending writes coalesce.

<a name="classatlas_1_1mvvm_1_1view__model_1accab505453ec29a7aaa07f44b4d89acd"></a>

### `add_integer`

```cpp
void atlas::mvvm::view_model::add_integer(field_handle slot, std::int64_t delta)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/mvvm/include/atlas/mvvm/view_model.hpp#L104)

Queue an ordered checked integer delta.

<a name="classatlas_1_1mvvm_1_1view__model_1adca4277103628f4b49a89ab6b92acfbb"></a>

### `add_number`

```cpp
void atlas::mvvm::view_model::add_number(field_handle slot, double delta)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/mvvm/include/atlas/mvvm/view_model.hpp#L106)

Queue an ordered finite numeric delta.

<a name="classatlas_1_1mvvm_1_1view__model_1a4420e0b939f977a11072a96d0490f73f"></a>

### `invoke`

```cpp
void atlas::mvvm::view_model::invoke(action_handle slot, std::span< const value > arguments={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/mvvm/include/atlas/mvvm/view_model.hpp#L107)

Queue an action.

<a name="classatlas_1_1mvvm_1_1view__model_1a584907cf7f2208dc73b440fbb6369d40"></a>

### `emit`

```cpp
void atlas::mvvm::view_model::emit(event_handle slot, std::span< const value > arguments={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/mvvm/include/atlas/mvvm/view_model.hpp#L108)

Queue an explicit event.

<a name="classatlas_1_1mvvm_1_1view__model_1ac638cef18ae180c689476e66b95aab75"></a>

### `subscribe`

```cpp
subscription atlas::mvvm::view_model::subscribe(field_handle slot, std::shared_ptr< observer > listener)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/mvvm/include/atlas/mvvm/view_model.hpp#L110)

Between flushes.

<a name="classatlas_1_1mvvm_1_1view__model_1a625f3c0160f160df523e468a2ffb5e1c"></a>

### `subscribe`

```cpp
subscription atlas::mvvm::view_model::subscribe(action_handle slot, std::shared_ptr< observer > listener)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/mvvm/include/atlas/mvvm/view_model.hpp#L112)

Between flushes.

<a name="classatlas_1_1mvvm_1_1view__model_1ab8f1f64f3dd73a780dd257f87e17ec36"></a>

### `subscribe`

```cpp
subscription atlas::mvvm::view_model::subscribe(event_handle slot, std::shared_ptr< observer > listener)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/mvvm/include/atlas/mvvm/view_model.hpp#L114)

Between flushes.

<a name="classatlas_1_1mvvm_1_1view__model_1a1f439b6dc011b60614875cf9e6c12e90"></a>

### `unsubscribe`

```cpp
void atlas::mvvm::view_model::unsubscribe(subscription token)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/mvvm/include/atlas/mvvm/view_model.hpp#L116)

Idempotent; safe from the current callback.

<a name="classatlas_1_1mvvm_1_1view__model_1a3d218df7f949316a8bea450d01588b8d"></a>

### `flush`

```cpp
void atlas::mvvm::view_model::flush()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/mvvm/include/atlas/mvvm/view_model.hpp#L117)

Iterative owner dispatch; callback demands append to the same bounded queue.

<a name="classatlas_1_1mvvm_1_1view__model_1afaf6103b98d03cef02207d1a1725896f"></a>

### `capture`

```cpp
collection_view atlas::mvvm::view_model::capture(collection_handle slot) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/mvvm/include/atlas/mvvm/view_model.hpp#L118)

Retain committed immutable state.

<a name="classatlas_1_1mvvm_1_1view__model_1a553349e4fec3e9a518fed7abbb61631e"></a>

### `submit`

```cpp
void atlas::mvvm::view_model::submit(collection_handle slot, std::span< const collection_edit > edits)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/mvvm/include/atlas/mvvm/view_model.hpp#L119)

Atomic admission/publication.

<a name="classatlas_1_1mvvm_1_1view__model_1a720444f896a90243e4e45c82f10f106e"></a>

### `subscribe`

```cpp
subscription atlas::mvvm::view_model::subscribe(collection_handle slot, std::shared_ptr< observer > listener)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/mvvm/include/atlas/mvvm/view_model.hpp#L121)

Ordered owner delivery.

<a name="classatlas_1_1mvvm_1_1view__model_1a0d2450667292e3a83c0077b0da667b37"></a>

### `submit`

```cpp
void atlas::mvvm::view_model::submit(std::span< const command > commands)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/mvvm/include/atlas/mvvm/view_model.hpp#L123)

Admit all demands or preserve prior queue.

<a name="classatlas_1_1mvvm_1_1view__model_1a63b9ae3fc7d9ecd01e5b5db31145e7fb"></a>

### `reset`

```cpp
void atlas::mvvm::view_model::reset()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/mvvm/include/atlas/mvvm/view_model.hpp#L124)

Discard pending demands/failure; preserve already committed values.

<a name="classatlas_1_1mvvm_1_1view__model_1a27e021076af40311838303657bfd7eff"></a>

### `inspect`

```cpp
statistics atlas::mvvm::view_model::inspect() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9dbdd1b107c36742e562b971baa00c17dfb43bc2/libs/mvvm/include/atlas/mvvm/view_model.hpp#L125)

Current owner statistics.

