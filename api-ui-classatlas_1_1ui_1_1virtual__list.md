# atlas::ui::virtual_list

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/fd31eca2f0b4cce4cbc9eb4d0567be06717c8cd3/libs/ui/include/atlas/ui/virtual_list.hpp#L77)

One vertical scroll owner, one logical source, bounded rows and no private worker pool.

## Public Type

<a name="classatlas_1_1ui_1_1virtual__list_1a3066b5581c3463c72086c887a62a6bcf"></a>

### `factory`

```cpp
using atlas::ui::virtual_list::factory = 
std::function<void(row_context&)>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/fd31eca2f0b4cce4cbc9eb4d0567be06717c8cd3/libs/ui/include/atlas/ui/virtual_list.hpp#L80)

Serial fresh binding; heavy work uses jobs.

## Public Func

<a name="classatlas_1_1ui_1_1virtual__list_1a54008bb20a41392c22eda489f7bc8456"></a>

### `virtual_list`

```cpp
atlas::ui::virtual_list::virtual_list(element_tree &tree, input_session &input, element_handle viewport, jobs::job_dispatcher dispatcher, factory create, virtual_list_limits limits={}, std::shared_ptr< std::pmr::memory_resource > memory={}, diagnostics::services destinations={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/fd31eca2f0b4cce4cbc9eb4d0567be06717c8cd3/libs/ui/include/atlas/ui/virtual_list.hpp#L82)

Borrow idle owner objects.

<a name="classatlas_1_1ui_1_1virtual__list_1ab49dec79492d479e71f1346b291d224b"></a>

### `~virtual_list`

```cpp
atlas::ui::virtual_list::~virtual_list()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/fd31eca2f0b4cce4cbc9eb4d0567be06717c8cd3/libs/ui/include/atlas/ui/virtual_list.hpp#L86)

Call detach before destruction to remove owned UI; no implicit callbacks.

<a name="classatlas_1_1ui_1_1virtual__list_1a49ea59d1448027f9343195071584ab6d"></a>

### `virtual_list`

```cpp
atlas::ui::virtual_list::virtual_list(const virtual_list &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/fd31eca2f0b4cce4cbc9eb4d0567be06717c8cd3/libs/ui/include/atlas/ui/virtual_list.hpp#L87)

Exactly one realization owner.

<a name="classatlas_1_1ui_1_1virtual__list_1a94a5b47db26d1c21a74d2c1b4b7a2ce6"></a>

### `operator=`

```cpp
virtual_list & atlas::ui::virtual_list::operator=(const virtual_list &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/fd31eca2f0b4cce4cbc9eb4d0567be06717c8cd3/libs/ui/include/atlas/ui/virtual_list.hpp#L88)

No shared mutable controller.

<a name="classatlas_1_1ui_1_1virtual__list_1a5688de116d54fbbbd030f6a95df129b4"></a>

### `update`

```cpp
void atlas::ui::virtual_list::update(std::shared_ptr< const item_source > source, float viewport_height, const jobs::job_options &options={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/fd31eca2f0b4cce4cbc9eb4d0567be06717c8cd3/libs/ui/include/atlas/ui/virtual_list.hpp#L90)

Between frames, stage source/range/rows, join metadata work, then publish atomically.

<a name="classatlas_1_1ui_1_1virtual__list_1a38c4c7a6bec54b06b15a6bf81fb8ffc7"></a>

### `request_focus`

```cpp
void atlas::ui::virtual_list::request_focus(item_key key)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/fd31eca2f0b4cce4cbc9eb4d0567be06717c8cd3/libs/ui/include/atlas/ui/virtual_list.hpp#L92)

Queue logical reveal, including an unrealized item.

<a name="classatlas_1_1ui_1_1virtual__list_1a2cf10c5dbba8d4645e6261f4d50f7843"></a>

### `restore_focus`

```cpp
void atlas::ui::virtual_list::restore_focus()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/fd31eca2f0b4cce4cbc9eb4d0567be06717c8cd3/libs/ui/include/atlas/ui/virtual_list.hpp#L93)

After input.begin_frame, before process; focus the realized target.

<a name="classatlas_1_1ui_1_1virtual__list_1acba911b9e7c2cfbca80fadfc2f1768e0"></a>

### `focused_item`

```cpp
item_key atlas::ui::virtual_list::focused_item() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/fd31eca2f0b4cce4cbc9eb4d0567be06717c8cd3/libs/ui/include/atlas/ui/virtual_list.hpp#L94)

Logical focus survives manual scroll and physical recycling.

<a name="classatlas_1_1ui_1_1virtual__list_1aecd6cca44d96dee68100c555ee4c6e1a"></a>

### `configure_navigation`

```cpp
void atlas::ui::virtual_list::configure_navigation(scroll_navigation_actions actions)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/fd31eca2f0b4cce4cbc9eb4d0567be06717c8cd3/libs/ui/include/atlas/ui/virtual_list.hpp#L95)

Optional semantic action IDs.

<a name="classatlas_1_1ui_1_1virtual__list_1a425b9db29230dc4ca5c4b624cf75a518"></a>

### `accepts`

```cpp
bool atlas::ui::virtual_list::accepts(row_ticket ticket) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/fd31eca2f0b4cce4cbc9eb4d0567be06717c8cd3/libs/ui/include/atlas/ui/virtual_list.hpp#L96)

Owner-only stale completion validation.

<a name="classatlas_1_1ui_1_1virtual__list_1a0e52cfe49bf3ea91ccf54dff4f8a1568"></a>

### `rows`

```cpp
std::span< const realized_row > atlas::ui::virtual_list::rows() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/fd31eca2f0b4cce4cbc9eb4d0567be06717c8cd3/libs/ui/include/atlas/ui/virtual_list.hpp#L97)

Logical-order realized records, borrowed view.

<a name="classatlas_1_1ui_1_1virtual__list_1a4a9b39d121e79e477a7ab0193b647dcf"></a>

### `statistics`

```cpp
virtual_list_statistics atlas::ui::virtual_list::statistics() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/fd31eca2f0b4cce4cbc9eb4d0567be06717c8cd3/libs/ui/include/atlas/ui/virtual_list.hpp#L98)

Successful publication observations.

<a name="classatlas_1_1ui_1_1virtual__list_1a92d01b994071ded9bf17ac7aa5ee6eb2"></a>

### `detach`

```cpp
void atlas::ui::virtual_list::detach()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/fd31eca2f0b4cce4cbc9eb4d0567be06717c8cd3/libs/ui/include/atlas/ui/virtual_list.hpp#L99)

Between frames, remove owned content and retire all owned input bindings.

