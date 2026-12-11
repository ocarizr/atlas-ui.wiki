# atlas::ui_mvvm::item_binding

[Library index](library-ui_mvvm)

[Source](https://github.com/ocarizr/atlas-ui/blob/74a4bd9c6b2c8b2f97e9fdaac7795478f94f6b29/libs/ui_mvvm/include/atlas/ui_mvvm/item_binding.hpp#L17)

Immutable compiled binding; the caller validates its entry ticket before reverse use.

## Public Func

<a name="classatlas_1_1ui__mvvm_1_1item__binding_1a51b9a70fc38b59e3390428e2f0de4076"></a>

### `item_binding`

```cpp
atlas::ui_mvvm::item_binding::item_binding(const mvvm::schema &schema, mvvm::collection_handle collection, const binding_definition &definition, mvvm::value absent)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/74a4bd9c6b2c8b2f97e9fdaac7795478f94f6b29/libs/ui_mvvm/include/atlas/ui_mvvm/item_binding.hpp#L21)

Resolve field/type once and validate the explicit absent value eagerly.

<a name="classatlas_1_1ui__mvvm_1_1item__binding_1abcfdaa17f82138be834d186db642b743"></a>

### `read`

```cpp
ui::property_value atlas::ui_mvvm::item_binding::read(const mvvm::collection_view &source, std::optional< mvvm::item_handle > item) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/74a4bd9c6b2c8b2f97e9fdaac7795478f94f6b29/libs/ui_mvvm/include/atlas/ui_mvvm/item_binding.hpp#L24)

Read a captured record or convert the explicit absent value without a fake key.

<a name="classatlas_1_1ui__mvvm_1_1item__binding_1a8ab03c5a0e30fece8a37dc570df36559"></a>

### `write_back`

```cpp
void atlas::ui_mvvm::item_binding::write_back(mvvm::view_model &model, mvvm::item_handle item, ui::property_value value) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/74a4bd9c6b2c8b2f97e9fdaac7795478f94f6b29/libs/ui_mvvm/include/atlas/ui_mvvm/item_binding.hpp#L27)

Validate current insertion identity and queue one typed edit on the owner.

