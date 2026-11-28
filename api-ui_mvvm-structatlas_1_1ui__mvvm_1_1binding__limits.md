# atlas::ui_mvvm::binding_limits

[Library index](library-ui_mvvm)

[Source](https://github.com/ocarizr/atlas-ui/blob/3ff503657db45a632a74d94c4ef3697e2b4a71ed/libs/ui_mvvm/include/atlas/ui_mvvm/binding_session.hpp#L34)

Bounded per-adapter state; no scheduler or private worker pool.

## Public Attrib

<a name="structatlas_1_1ui__mvvm_1_1binding__limits_1a5a2eda392b68390b092b842eff7fe985"></a>

### `max_bindings`

```cpp
std::size_t atlas::ui_mvvm::binding_limits::max_bindings = 256
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3ff503657db45a632a74d94c4ef3697e2b4a71ed/libs/ui_mvvm/include/atlas/ui_mvvm/binding_session.hpp#L36)

At most 65536 distinct active property bindings.

