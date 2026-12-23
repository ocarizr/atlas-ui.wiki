# atlas::ui::element_tree

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/ui/include/atlas/ui/element_tree.hpp#L24)

Owner-affine EnTT-backed state; workers consume immutable snapshots, not this tree.

## Friend

<a name="classatlas_1_1ui_1_1element__tree_1a119645364fdc9abbee4b634e5c33eccc"></a>

### `detail::tree_edit`

```cpp
friend class detail::tree_edit
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/ui/include/atlas/ui/element_tree.hpp#L89)

Atomic bounded list publication, never a public registry API.

## Public Func

<a name="classatlas_1_1ui_1_1element__tree_1ad9d4e3996519ab81f2757b2fc1cbb95b"></a>

### `element_tree`

```cpp
atlas::ui::element_tree::element_tree(tree_limits limits={}, std::shared_ptr< std::pmr::memory_resource > memory={}, diagnostics::services destinations={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/ui/include/atlas/ui/element_tree.hpp#L27)

Reserve structural scratch.

<a name="classatlas_1_1ui_1_1element__tree_1a7e8a164df08ecbf66982ef38512dc12a"></a>

### `~element_tree`

```cpp
atlas::ui::element_tree::~element_tree()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/ui/include/atlas/ui/element_tree.hpp#L30)

Destroy on the creating thread, after stopping all borrowers.

<a name="classatlas_1_1ui_1_1element__tree_1a0b171cc6b909ecc1736bd4f0dc93ed28"></a>

### `element_tree`

```cpp
atlas::ui::element_tree::element_tree(const element_tree &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/ui/include/atlas/ui/element_tree.hpp#L31)

A mutable session has one owner.

<a name="classatlas_1_1ui_1_1element__tree_1a9b95b230ffe87bb67124d917280b7bf0"></a>

### `operator=`

```cpp
element_tree & atlas::ui::element_tree::operator=(const element_tree &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/ui/include/atlas/ui/element_tree.hpp#L32)

Sessions cannot be aliased by copy.

<a name="classatlas_1_1ui_1_1element__tree_1ada7ee5a7af11479c8e5978c1f8c8ee7e"></a>

### `create`

```cpp
element_handle atlas::ui::element_tree::create(element_handle parent={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/ui/include/atlas/ui/element_tree.hpp#L33)

Append a child or an independent root.

<a name="classatlas_1_1ui_1_1element__tree_1a4c25769be1b4c291e898ae8e741370e9"></a>

### `remove`

```cpp
void atlas::ui::element_tree::remove(element_handle target)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/ui/include/atlas/ui/element_tree.hpp#L34)

Remove the complete subtree; invalidate generations.

<a name="classatlas_1_1ui_1_1element__tree_1afd52dae5a1fac9037bd65b09d75b832d"></a>

### `reparent`

```cpp
void atlas::ui::element_tree::reparent(element_handle target, element_handle parent={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/ui/include/atlas/ui/element_tree.hpp#L35)

Reject cycles atomically.

<a name="classatlas_1_1ui_1_1element__tree_1aee580bead26b74dd3b264f822b1e37de"></a>

### `contains`

```cpp
bool atlas::ui::element_tree::contains(element_handle target) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/ui/include/atlas/ui/element_tree.hpp#L36)

Foreign/stale/invalid handles return false.

<a name="classatlas_1_1ui_1_1element__tree_1a16747859c8e0bda04fee5e4749985d7c"></a>

### `size`

```cpp
std::size_t atlas::ui::element_tree::size() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/ui/include/atlas/ui/element_tree.hpp#L37)

Live elements across all roots.

<a name="classatlas_1_1ui_1_1element__tree_1aa0c3c5baa180849f8db45810ecd61d81"></a>

### `parent`

```cpp
element_handle atlas::ui::element_tree::parent(element_handle target) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/ui/include/atlas/ui/element_tree.hpp#L38)

Empty handle for a root.

<a name="classatlas_1_1ui_1_1element__tree_1ab0f7cb3ba2a6073d08984080783d3677"></a>

### `first_child`

```cpp
element_handle atlas::ui::element_tree::first_child(element_handle target) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/ui/include/atlas/ui/element_tree.hpp#L39)

Empty when no children exist.

<a name="classatlas_1_1ui_1_1element__tree_1adb435bddb82c52b538c042b167852dc3"></a>

### `next_sibling`

```cpp
element_handle atlas::ui::element_tree::next_sibling(element_handle target) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/ui/include/atlas/ui/element_tree.hpp#L40)

Stable insertion-order traversal.

<a name="classatlas_1_1ui_1_1element__tree_1a7cfba2895e597830182cae0b3bb61a8e"></a>

### `requested`

```cpp
requested_properties atlas::ui::element_tree::requested(element_handle target) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/ui/include/atlas/ui/element_tree.hpp#L41)

Pending writes are invisible.

<a name="classatlas_1_1ui_1_1element__tree_1acb618271ee1ab1f638d47dc594391ea8"></a>

### `text`

```cpp
std::string_view atlas::ui::element_tree::text(element_handle target) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/ui/include/atlas/ui/element_tree.hpp#L42)

Borrow until the next text write.

<a name="classatlas_1_1ui_1_1element__tree_1a2b7652ac9207ea27da75f6af04a4a2be"></a>

### `dirty`

```cpp
invalidation atlas::ui::element_tree::dirty(element_handle target) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/ui/include/atlas/ui/element_tree.hpp#L43)

Read local accumulated work flags.

<a name="classatlas_1_1ui_1_1element__tree_1a272e80b05436498b65285a6024599571"></a>

### `acknowledge`

```cpp
void atlas::ui::element_tree::acknowledge(element_handle target)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/ui/include/atlas/ui/element_tree.hpp#L44)

Clear only this live element's work flags.

<a name="classatlas_1_1ui_1_1element__tree_1ab65f02b8a1b082c5faf241a59702c4ff"></a>

### `commands`

```cpp
command_buffer & atlas::ui::element_tree::commands()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/ui/include/atlas/ui/element_tree.hpp#L45)

Sole session-bound stream; reference cannot outlive the tree.

<a name="classatlas_1_1ui_1_1element__tree_1a053cc7a3e0ab92e3d26b317d6964222b"></a>

### `apply`

```cpp
void atlas::ui::element_tree::apply(const command_batch &batch)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/ui/include/atlas/ui/element_tree.hpp#L46)

Ordered, all-or-nothing scalar state publication.

<a name="classatlas_1_1ui_1_1element__tree_1ae52ddcedb676567846fdd76d857c9d28"></a>

### `snapshot`

```cpp
element_snapshot atlas::ui::element_tree::snapshot() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/ui/include/atlas/ui/element_tree.hpp#L48)

Copy committed values and links; never clears dirty flags.

<a name="classatlas_1_1ui_1_1element__tree_1adb17c94340bdb61a66ecacadb593bb49"></a>

### `set_layout`

```cpp
void atlas::ui::element_tree::set_layout(element_handle target, const layout_style &style)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/ui/include/atlas/ui/element_tree.hpp#L49)

Validate before changing inputs.

<a name="classatlas_1_1ui_1_1element__tree_1a3738308db25cbc49337b6b458f8bf9f8"></a>

### `layout`

```cpp
layout_style atlas::ui::element_tree::layout(element_handle target) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/ui/include/atlas/ui/element_tree.hpp#L51)

Committed parameters by value.

<a name="classatlas_1_1ui_1_1element__tree_1abbb353cff32636533c32ad773eb8ef3a"></a>

### `set_panel`

```cpp
void atlas::ui::element_tree::set_panel(element_handle target, const panel_layout &panel)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/ui/include/atlas/ui/element_tree.hpp#L52)

Validate policy and child slots atomically.

<a name="classatlas_1_1ui_1_1element__tree_1a4358460502801fb005b15f7a84f140d6"></a>

### `panel`

```cpp
panel_layout atlas::ui::element_tree::panel(element_handle target) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/ui/include/atlas/ui/element_tree.hpp#L54)

Typed container policy by value.

<a name="classatlas_1_1ui_1_1element__tree_1a94f416eda2f415173e1e61379ff8c2d6"></a>

### `set_canvas_slot`

```cpp
void atlas::ui::element_tree::set_canvas_slot(element_handle target, const canvas_slot &slot)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/ui/include/atlas/ui/element_tree.hpp#L55)

Require a canvas parent.

<a name="classatlas_1_1ui_1_1element__tree_1a500205b6afcb33586c1f30dfdd58f8cc"></a>

### `reset_canvas_slot`

```cpp
void atlas::ui::element_tree::reset_canvas_slot(element_handle target)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/ui/include/atlas/ui/element_tree.hpp#L57)

Restore implicit default placement.

<a name="classatlas_1_1ui_1_1element__tree_1a5977d3277e59408b7777127d3832c1b8"></a>

### `canvas_slot_for`

```cpp
std::optional< canvas_slot > atlas::ui::element_tree::canvas_slot_for(element_handle target) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/ui/include/atlas/ui/element_tree.hpp#L59)

Empty outside a canvas relationship.

<a name="classatlas_1_1ui_1_1element__tree_1a1bf91e718b706dd70cf816fbeae798da"></a>

### `set_stack_slot`

```cpp
void atlas::ui::element_tree::set_stack_slot(element_handle target, const stack_slot &slot)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/ui/include/atlas/ui/element_tree.hpp#L60)

Validate parent, order and weights.

<a name="classatlas_1_1ui_1_1element__tree_1ad525a33926bca26b87eb97f7429b916b"></a>

### `reset_stack_slot`

```cpp
void atlas::ui::element_tree::reset_stack_slot(element_handle target)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/ui/include/atlas/ui/element_tree.hpp#L62)

Restore default parent-owned metadata.

<a name="classatlas_1_1ui_1_1element__tree_1a7c775fc6a09f7b7b8f889c435e916f2f"></a>

### `set_grid_slot`

```cpp
void atlas::ui::element_tree::set_grid_slot(element_handle target, const grid_slot &slot)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/ui/include/atlas/ui/element_tree.hpp#L63)

Validate a grid relationship.

<a name="classatlas_1_1ui_1_1element__tree_1a6079e60ad4321e12bf7b35e961ef0d76"></a>

### `reset_grid_slot`

```cpp
void atlas::ui::element_tree::reset_grid_slot(element_handle target)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/ui/include/atlas/ui/element_tree.hpp#L65)

Restore stable automatic grid placement.

<a name="classatlas_1_1ui_1_1element__tree_1acc9d1cb527167e5dc8caa4ed08b33f1d"></a>

### `grid_slot_for`

```cpp
std::optional< grid_slot > atlas::ui::element_tree::grid_slot_for(element_handle target) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/ui/include/atlas/ui/element_tree.hpp#L66)

Empty outside a grid.

<a name="classatlas_1_1ui_1_1element__tree_1ae2f7603de9d9684c5d41c4b5b4089899"></a>

### `stack_slot_for`

```cpp
std::optional< stack_slot > atlas::ui::element_tree::stack_slot_for(element_handle target) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/ui/include/atlas/ui/element_tree.hpp#L68)

Empty outside stack relationships.

<a name="classatlas_1_1ui_1_1element__tree_1a24bbbc7b6055a2419630d19307aae1a4"></a>

### `set_boundaries`

```cpp
void atlas::ui::element_tree::set_boundaries(element_handle target, const layout_boundaries &boundaries)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/ui/include/atlas/ui/element_tree.hpp#L70)

Validate sibling scope, axis conflicts and acyclicity before changing state.

<a name="classatlas_1_1ui_1_1element__tree_1a938400fbc92459563ecb0aa256006583"></a>

### `reset_boundaries`

```cpp
void atlas::ui::element_tree::reset_boundaries(element_handle target)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/ui/include/atlas/ui/element_tree.hpp#L71)

Remove both dependencies atomically.

<a name="classatlas_1_1ui_1_1element__tree_1a5f04e0ea52a15c52515aeb59b667f24c"></a>

### `boundaries`

```cpp
layout_boundaries atlas::ui::element_tree::boundaries(element_handle target) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/ui/include/atlas/ui/element_tree.hpp#L72)

Empty when no overrides exist.

<a name="classatlas_1_1ui_1_1element__tree_1a95432a336806ecb833e7e64b8296a8a8"></a>

### `set_visual`

```cpp
void atlas::ui::element_tree::set_visual(element_handle target, visual_style visual)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/ui/include/atlas/ui/element_tree.hpp#L73)

Paint-only general transform origin.

<a name="classatlas_1_1ui_1_1element__tree_1adce11f6887312f06641accd9e779661d"></a>

### `visual`

```cpp
visual_style atlas::ui::element_tree::visual(element_handle target) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/ui/include/atlas/ui/element_tree.hpp#L75)

Return committed metadata by value.

<a name="classatlas_1_1ui_1_1element__tree_1a7fc972253750dd2a94d0ec2d00f912ea"></a>

### `set_paint`

```cpp
void atlas::ui::element_tree::set_paint(element_handle target, const paint_style &style)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/ui/include/atlas/ui/element_tree.hpp#L76)

Validate paint-only state.

<a name="classatlas_1_1ui_1_1element__tree_1ae4aafd1e9bf032848e1927e945695cb2"></a>

### `paint`

```cpp
paint_style atlas::ui::element_tree::paint(element_handle target) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/ui/include/atlas/ui/element_tree.hpp#L77)

Return sparse metadata or its defaults.

<a name="classatlas_1_1ui_1_1element__tree_1a662814d435fe7b93de0d465ffebb0543"></a>

### `set_material`

```cpp
void atlas::ui::element_tree::set_material(element_handle target, const material_style &value)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/ui/include/atlas/ui/element_tree.hpp#L78)

Copy resolved values.

<a name="classatlas_1_1ui_1_1element__tree_1abc2806f9e65baafa2701c5624736007e"></a>

### `material`

```cpp
std::optional< material_style > atlas::ui::element_tree::material(element_handle target) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/ui/include/atlas/ui/element_tree.hpp#L80)

Read instance values.

<a name="classatlas_1_1ui_1_1element__tree_1aca7be88e938867bc8132f3a4eece3484"></a>

### `set_viewport`

```cpp
void atlas::ui::element_tree::set_viewport(layout_rect viewport)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/ui/include/atlas/ui/element_tree.hpp#L81)

Changed bounds invalidate all computed geometry.

<a name="classatlas_1_1ui_1_1element__tree_1a914ba9468acb2040b43e17bca8c381e2"></a>

### `set_scrollbar`

```cpp
void atlas::ui::element_tree::set_scrollbar(element_handle target, const scrollbar_style &style)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/ui/include/atlas/ui/element_tree.hpp#L82)

Validate a sparse chrome link.

<a name="classatlas_1_1ui_1_1element__tree_1af25c594ee3a58ce712d24ae4a72c5ee2"></a>

### `reset_scrollbar`

```cpp
void atlas::ui::element_tree::reset_scrollbar(element_handle target)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/ui/include/atlas/ui/element_tree.hpp#L84)

Remove only the chrome behavior and thumb.

<a name="classatlas_1_1ui_1_1element__tree_1adac40e02cbe5b4d9374c82c23d03e83c"></a>

### `publish_layout`

```cpp
void atlas::ui::element_tree::publish_layout(const layout_snapshot &result)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/ui/include/atlas/ui/element_tree.hpp#L85)

Atomically reject old/foreign inputs.

<a name="classatlas_1_1ui_1_1element__tree_1a112e07c9a312717ec8ffef91bd20803d"></a>

### `computed`

```cpp
std::optional< layout_geometry > atlas::ui::element_tree::computed(element_handle target) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/ui/include/atlas/ui/element_tree.hpp#L87)

Empty until current geometry is published.

