# atlas::ui_content::generation_session

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/40026fa8158aaa9680ffecb7927f59f414fc4266/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L95)

One transaction coordinates every dirty collection host in this UI instance.

## Public Func

<a name="classatlas_1_1ui__content_1_1generation__session_1a59b7f67f5bb1498d94d109b91f244d20"></a>

### `generation_session`

```cpp
atlas::ui_content::generation_session::generation_session(ui::element_tree &tree, ui::input_session &input, generation_limits limits={}, std::shared_ptr< std::pmr::memory_resource > memory={}, diagnostics::services destinations={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/40026fa8158aaa9680ffecb7927f59f414fc4266/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L98)

Borrow idle owners.

<a name="classatlas_1_1ui__content_1_1generation__session_1ad1c236a0d3c40648bd58ad6dba2d9a90"></a>

### `~generation_session`

```cpp
atlas::ui_content::generation_session::~generation_session()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/40026fa8158aaa9680ffecb7927f59f414fc4266/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L102)

Unsubscribe and invalidate tickets without user callbacks.

<a name="classatlas_1_1ui__content_1_1generation__session_1aaa4e7e61356376480dd3792fdb9ad6d7"></a>

### `generation_session`

```cpp
atlas::ui_content::generation_session::generation_session(const generation_session &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/40026fa8158aaa9680ffecb7927f59f414fc4266/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L103)

One mutable realization owner.

<a name="classatlas_1_1ui__content_1_1generation__session_1ae889b670dcfe66904ac32993e975e15b"></a>

### `operator=`

```cpp
generation_session & atlas::ui_content::generation_session::operator=(const generation_session &)=delete
```

[Source](https://github.com/ocarizr/atlas-ui/blob/40026fa8158aaa9680ffecb7927f59f414fc4266/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L104)

Never alias ownership.

<a name="classatlas_1_1ui__content_1_1generation__session_1a83408b3830c877cebb645e42499ee69c"></a>

### `add`

```cpp
std::size_t atlas::ui_content::generation_session::add(ui::element_handle host, std::shared_ptr< mvvm::view_model > model, mvvm::collection_handle collection, entry_factory factory={}, generation_policy policy={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/40026fa8158aaa9680ffecb7927f59f414fc4266/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L105)

Compile an observable source route.

<a name="classatlas_1_1ui__content_1_1generation__session_1a197819225b089d90028739638a1de88d"></a>

### `add`

```cpp
std::size_t atlas::ui_content::generation_session::add(ui::element_handle host, const mvvm::schema &schema, mvvm::collection_handle collection, const mvvm::collection_view &source, entry_factory factory={}, generation_policy policy={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/40026fa8158aaa9680ffecb7927f59f414fc4266/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L108)

Read-only source.

<a name="classatlas_1_1ui__content_1_1generation__session_1a3c611e8a11d9c7d5055b1b070801814a"></a>

### `replace`

```cpp
void atlas::ui_content::generation_session::replace(std::size_t host, const mvvm::collection_view &source)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/40026fa8158aaa9680ffecb7927f59f414fc4266/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L112)

Immutable source replacement.

<a name="classatlas_1_1ui__content_1_1generation__session_1a5ce383762f344788ff88a7f6fdbcbfa0"></a>

### `synchronize`

```cpp
void atlas::ui_content::generation_session::synchronize(const std::stop_token &cancellation={})
```

[Source](https://github.com/ocarizr/atlas-ui/blob/40026fa8158aaa9680ffecb7927f59f414fc4266/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L114)

Between frames, atomic all-host update.

<a name="classatlas_1_1ui__content_1_1generation__session_1a681a63e7c4ce6cec0d145aacf287e805"></a>

### `invalidate`

```cpp
void atlas::ui_content::generation_session::invalidate(std::size_t host)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/40026fa8158aaa9680ffecb7927f59f414fc4266/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L116)

Mark externally changed entry-local values dirty.

<a name="classatlas_1_1ui__content_1_1generation__session_1a75d1a530b52a153a7680e7418c15d5e6"></a>

### `revision`

```cpp
std::uint64_t atlas::ui_content::generation_session::revision() const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/40026fa8158aaa9680ffecb7927f59f414fc4266/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L118)

Successful publication count, unchanged by no-ops or failures.

<a name="classatlas_1_1ui__content_1_1generation__session_1a9cd6ffef520e9b6999aa41e4bae6730c"></a>

### `entries`

```cpp
std::span< const entry_ticket > atlas::ui_content::generation_session::entries(std::size_t host) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/40026fa8158aaa9680ffecb7927f59f414fc4266/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L119)

Until next publication.

<a name="classatlas_1_1ui__content_1_1generation__session_1a324f17133228c251041ee753ff75d689"></a>

### `accepts`

```cpp
bool atlas::ui_content::generation_session::accepts(const entry_ticket &ticket) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/40026fa8158aaa9680ffecb7927f59f414fc4266/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L120)

Owner-only full completion validation.

<a name="classatlas_1_1ui__content_1_1generation__session_1abc8c470719768c02491369d37f622d32"></a>

### `find`

```cpp
ui::element_handle atlas::ui_content::generation_session::find(const entry_ticket &ticket, std::string_view id) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/40026fa8158aaa9680ffecb7927f59f414fc4266/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L121)

Scoped lookup.

<a name="classatlas_1_1ui__content_1_1generation__session_1a670811d7c4e2b049cacce1a811df4c8c"></a>

### `select`

```cpp
void atlas::ui_content::generation_session::select(std::size_t host, mvvm::item_handle item, bool selected)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/40026fa8158aaa9680ffecb7927f59f414fc4266/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L123)

Bounded logical state.

<a name="classatlas_1_1ui__content_1_1generation__session_1a780ce9c5b898043ad9493f240d1dd1de"></a>

### `selected`

```cpp
bool atlas::ui_content::generation_session::selected(std::size_t host, mvvm::item_handle item) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/40026fa8158aaa9680ffecb7927f59f414fc4266/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L125)

Includes source-only items.

<a name="classatlas_1_1ui__content_1_1generation__session_1afca3b77786ee1ac80a1d03c511160b4c"></a>

### `restore_focus`

```cpp
void atlas::ui_content::generation_session::restore_focus()
```

[Source](https://github.com/ocarizr/atlas-ui/blob/40026fa8158aaa9680ffecb7927f59f414fc4266/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L126)

After input begin_frame and before event routing.

