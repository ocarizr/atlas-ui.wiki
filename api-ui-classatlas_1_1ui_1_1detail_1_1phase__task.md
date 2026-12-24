# atlas::ui::detail::phase_task

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/ui/include/atlas/ui/detail/phase_work.hpp#L47)

Type erasure occurs once per coarse range, never per element.

## Public Func

<a name="classatlas_1_1ui_1_1detail_1_1phase__task_1af1c61693c5162609236f5fcdc42e5eb6"></a>

### `~phase_task`

```cpp
virtual atlas::ui::detail::phase_task::~phase_task()=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/ui/include/atlas/ui/detail/phase_work.hpp#L50)

Borrowed through execution; never escapes the joined call.

<a name="classatlas_1_1ui_1_1detail_1_1phase__task_1a8929961a2daad4a55d42c19a66f30d72"></a>

### `prepare`

```cpp
virtual void atlas::ui::detail::phase_task::prepare(std::shared_ptr< std::pmr::memory_resource > memory, phase_identity identity)=0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/ui/include/atlas/ui/detail/phase_work.hpp#L51)

Allocate before admitting workers.

<a name="classatlas_1_1ui_1_1detail_1_1phase__task_1ad91cef0f23587e51945ee2013cf727ba"></a>

### `run`

```cpp
virtual void atlas::ui::detail::phase_task::run(std::size_t first, std::size_t count, std::stop_token cancellation, jobs::job_context *context)=0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/ui/include/atlas/ui/detail/phase_work.hpp#L54)

Null context selects owner-thread execution.

