# atlas::ui::phase_results

[Library index](library-ui)

```cpp
template <typename T>
class atlas::ui::phase_results
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e9e0b061dfc7f6aeaa5fd657c567db3bd9eeafe9/libs/ui/include/atlas/ui/phase_results.hpp#L45)

Copies retain immutable values; publication to another thread still needs synchronization.

## Public Func

<a name="classatlas_1_1ui_1_1phase__results_1a4782561434f97300bb50cec9b585aef3"></a>

### `phase_results`

```cpp
atlas::ui::phase_results< T >::phase_results()=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e9e0b061dfc7f6aeaa5fd657c567db3bd9eeafe9/libs/ui/include/atlas/ui/phase_results.hpp#L48)

Empty identity-zero result, never a failed partial publication.

<a name="classatlas_1_1ui_1_1phase__results_1a284f3b80082a77b463baf8b66cdbeab9"></a>

### `identity`

```cpp
phase_identity atlas::ui::phase_results< T >::identity() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e9e0b061dfc7f6aeaa5fd657c567db3bd9eeafe9/libs/ui/include/atlas/ui/phase_results.hpp#L50)

Identify this joined phase without inspecting worker completion order.

<a name="classatlas_1_1ui_1_1phase__results_1ab26be85e434224014c2e5009b35972aa"></a>

### `values`

```cpp
std::span< const T > atlas::ui::phase_results< T >::values() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e9e0b061dfc7f6aeaa5fd657c567db3bd9eeafe9/libs/ui/include/atlas/ui/phase_results.hpp#L55)

Borrow only while at least one result copy remains alive.

