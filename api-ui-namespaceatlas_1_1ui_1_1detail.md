# atlas::ui::detail

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/04f54e94794f83d9316894f866ff911998a126c1/libs/ui/include/atlas/ui/commands.hpp#L119)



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

[Source](https://github.com/ocarizr/atlas-ui/blob/04f54e94794f83d9316894f866ff911998a126c1/libs/ui/include/atlas/ui/detail/phase_work.hpp#L35)

Reject null callbacks without depending on scheduler implementation helpers.

