# atlas::ui::row_context

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/55feba90698698f386e781d1de484023a2aa6a62/libs/ui/include/atlas/ui/virtual_list.hpp#L49)

Owner-only construction of a fresh row subtree; retain resources until retirement.

## Friend

<a name="classatlas_1_1ui_1_1row__context_1a8a13af244eb811cbd86613a6393f1cb4"></a>

### `detail::row_builder`

```cpp
friend class detail::row_builder
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55feba90698698f386e781d1de484023a2aa6a62/libs/ui/include/atlas/ui/virtual_list.hpp#L60)

Only the bounded staging owner constructs this facade.

## Public Func

<a name="classatlas_1_1ui_1_1row__context_1abae2ac887607bc91a321aa48ebd07f26"></a>

### `tree`

```cpp
element_tree & atlas::ui::row_context::tree() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55feba90698698f386e781d1de484023a2aa6a62/libs/ui/include/atlas/ui/virtual_list.hpp#L52)

Private draft, never the live UI session.

<a name="classatlas_1_1ui_1_1row__context_1a6f2f2b400038de90e4cd71f52c4f45d2"></a>

### `root`

```cpp
element_handle atlas::ui::row_context::root() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55feba90698698f386e781d1de484023a2aa6a62/libs/ui/include/atlas/ui/virtual_list.hpp#L53)

Already sized and positioned by the list.

<a name="classatlas_1_1ui_1_1row__context_1a5b2a4548519144e90e5bd871e14b4cef"></a>

### `row`

```cpp
const realized_row & atlas::ui::row_context::row() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55feba90698698f386e781d1de484023a2aa6a62/libs/ui/include/atlas/ui/virtual_list.hpp#L54)

Logical metadata plus future publication ticket.

<a name="classatlas_1_1ui_1_1row__context_1a70577ebd7e081bc228faa73ac44439bf"></a>

### `bind`

```cpp
void atlas::ui::row_context::bind(element_handle target, std::shared_ptr< input_handler > handler, interaction_options options={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55feba90698698f386e781d1de484023a2aa6a62/libs/ui/include/atlas/ui/virtual_list.hpp#L55)

Only this row or its descendants.

<a name="classatlas_1_1ui_1_1row__context_1a5ae769ef2e0a232bfcfacdbb022e2ca6"></a>

### `retain`

```cpp
void atlas::ui::row_context::retain(std::shared_ptr< void > resource)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55feba90698698f386e781d1de484023a2aa6a62/libs/ui/include/atlas/ui/virtual_list.hpp#L58)

RAII subscriptions/assets, released after cleanup.

