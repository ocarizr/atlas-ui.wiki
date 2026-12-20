# atlas::ui_mvvm::binding_handle

[Library index](library-ui_mvvm)

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/ui_mvvm/include/atlas/ui_mvvm/binding_session.hpp#L27)

Owner-local binding identity; removed targets and recycled slots cannot inherit it.

## Public Attrib

<a name="structatlas_1_1ui__mvvm_1_1binding__handle_1ac227d2057e8eee295c553deef3ee1577"></a>

### `session`

```cpp
std::uint64_t atlas::ui_mvvm::binding_handle::session = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/ui_mvvm/include/atlas/ui_mvvm/binding_session.hpp#L29)

Binding-session identity.

<a name="structatlas_1_1ui__mvvm_1_1binding__handle_1aa9162316980cdcad35690e726d979ccc"></a>

### `sequence`

```cpp
std::uint64_t atlas::ui_mvvm::binding_handle::sequence = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/ui_mvvm/include/atlas/ui_mvvm/binding_session.hpp#L30)

Never reused within this session.

