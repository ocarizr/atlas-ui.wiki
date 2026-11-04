# atlas::ui::phase_range

[Library index](library-ui)

```cpp
template <typename Input, typename Output>
struct atlas::ui::phase_range
```

[Source](https://github.com/ocarizr/atlas-ui/blob/66631f82a5b18abf3f9564e20be440abb1dfa469/libs/ui/include/atlas/ui/detail/phase_work.hpp#L16)

Borrowed for one invocation only; outputs cover the same exclusive index interval as inputs.

## Public Attrib

<a name="structatlas_1_1ui_1_1phase__range_1a7f0e4335ff2b0fad3e5a7bbba7f61a65"></a>

### `inputs`

```cpp
std::span<const Input> atlas::ui::phase_range< Input, Output >::inputs
```

[Source](https://github.com/ocarizr/atlas-ui/blob/66631f82a5b18abf3f9564e20be440abb1dfa469/libs/ui/include/atlas/ui/detail/phase_work.hpp#L18)

Stable input slice; no live tree pointers are supplied.

<a name="structatlas_1_1ui_1_1phase__range_1af28fa79d521e5b453477cdbbb7b39c82"></a>

### `outputs`

```cpp
std::span<Output> atlas::ui::phase_range< Input, Output >::outputs
```

[Source](https://github.com/ocarizr/atlas-ui/blob/66631f82a5b18abf3f9564e20be440abb1dfa469/libs/ui/include/atlas/ui/detail/phase_work.hpp#L19)

Equal-length disjoint output slice, unpublished until join.

<a name="structatlas_1_1ui_1_1phase__range_1ace6b3f89a3517b02def23e241ffaf42a"></a>

### `first`

```cpp
std::size_t atlas::ui::phase_range< Input, Output >::first
```

[Source](https://github.com/ocarizr/atlas-ui/blob/66631f82a5b18abf3f9564e20be440abb1dfa469/libs/ui/include/atlas/ui/detail/phase_work.hpp#L20)

Original stable offset for deterministic indexing.

<a name="structatlas_1_1ui_1_1phase__range_1aaab4aebf020ba56be3fa3e72b24ae844"></a>

### `cancellation`

```cpp
std::stop_token atlas::ui::phase_range< Input, Output >::cancellation
```

[Source](https://github.com/ocarizr/atlas-ui/blob/66631f82a5b18abf3f9564e20be440abb1dfa469/libs/ui/include/atlas/ui/detail/phase_work.hpp#L21)

Cooperative frame token; expensive kernels should poll it.

## Public Func

<a name="structatlas_1_1ui_1_1phase__range_1a90cb59e53cfddf45cedff4887364b2e0"></a>

### `throw_if_cancelled`

```cpp
void atlas::ui::phase_range< Input, Output >::throw_if_cancelled() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/66631f82a5b18abf3f9564e20be440abb1dfa469/libs/ui/include/atlas/ui/detail/phase_work.hpp#L23)

Checkpoints do not roll back external side effects from arbitrary consumer code.

