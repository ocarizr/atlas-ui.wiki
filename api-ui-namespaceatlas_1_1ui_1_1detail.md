# atlas::ui::detail

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/9d1df00a2960dd64e57c4bbf74933ecb7db0883e/libs/ui/include/atlas/ui/commands.hpp#L96)



- [atlas::ui::detail::phase_storage](api-ui-structatlas_1_1ui_1_1detail_1_1phase__storage)

- [atlas::ui::detail::phase_task](api-ui-classatlas_1_1ui_1_1detail_1_1phase__task)

- [atlas::ui::detail::typed_phase_task](api-ui-classatlas_1_1ui_1_1detail_1_1typed__phase__task)

## Func

<a name="phase__work_8hpp_1a438054148e244436c96118cf476092d1"></a>

### `require_phase_function`

```cpp
template <typename Function>
void atlas::ui::detail::require_phase_function(const Function &function)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9d1df00a2960dd64e57c4bbf74933ecb7db0883e/libs/ui/include/atlas/ui/detail/phase_work.hpp#L35)

Reject null callbacks without depending on scheduler implementation helpers.

