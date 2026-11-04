# atlas::ui::detail::typed_phase_task

[Library index](library-ui)

```cpp
template <typename Input, typename Output, typename Function>
class atlas::ui::detail::typed_phase_task
```

[Source](https://github.com/ocarizr/atlas-ui/blob/dece52cc12db18a52dfd6487d45204c45d55d855/libs/ui/include/atlas/ui/detail/phase_work.hpp#L60)

Explicit payload stores a capture-free kernel and immutable borrowed input.

- [atlas::ui::detail::phase_task](api-ui-classatlas_1_1ui_1_1detail_1_1phase__task)

## Public Attrib

<a name="classatlas_1_1ui_1_1detail_1_1typed__phase__task_1a3aa15f95ffbd3dc4af174c3d3a9f4ead"></a>

### `output`

```cpp
std::shared_ptr<phase_storage<Output> > atlas::ui::detail::typed_phase_task< Input, Output, Function >::output
```

[Source](https://github.com/ocarizr/atlas-ui/blob/dece52cc12db18a52dfd6487d45204c45d55d855/libs/ui/include/atlas/ui/detail/phase_work.hpp#L100)

Published only after execute returns normally.

## Public Func

<a name="classatlas_1_1ui_1_1detail_1_1typed__phase__task_1a846ad9556137cf090da735b6807277fd"></a>

### `typed_phase_task`

```cpp
atlas::ui::detail::typed_phase_task< Input, Output, Function >::typed_phase_task(std::span< const Input > source, Function kernel)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/dece52cc12db18a52dfd6487d45204c45d55d855/libs/ui/include/atlas/ui/detail/phase_work.hpp#L63)

Caller retains inputs until execute returns on success or failure.

<a name="classatlas_1_1ui_1_1detail_1_1typed__phase__task_1a98be6f1ce9edd8df7a5d83300ace2481"></a>

### `prepare`

```cpp
void atlas::ui::detail::typed_phase_task< Input, Output, Function >::prepare(std::shared_ptr< std::pmr::memory_resource > memory, phase_identity identity) override
```

[Source](https://github.com/ocarizr/atlas-ui/blob/dece52cc12db18a52dfd6487d45204c45d55d855/libs/ui/include/atlas/ui/detail/phase_work.hpp#L68)

No mutable output is visible before every accepted job joins.

<a name="classatlas_1_1ui_1_1detail_1_1typed__phase__task_1ab358d137d30910a410c02cc7bc1f6cc2"></a>

### `run`

```cpp
void atlas::ui::detail::typed_phase_task< Input, Output, Function >::run(std::size_t first, std::size_t count, std::stop_token cancellation, jobs::job_context *context) override
```

[Source](https://github.com/ocarizr/atlas-ui/blob/dece52cc12db18a52dfd6487d45204c45d55d855/libs/ui/include/atlas/ui/detail/phase_work.hpp#L75)

Each worker holds declarations for the complete borrowed input/output slices.

