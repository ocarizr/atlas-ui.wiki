# atlas::ui::focus_navigation_options

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/c4e2ec55c67ceb116b1552be934c9016fe7577f3/libs/ui/include/atlas/ui/focus_navigation.hpp#L35)

Optional per-element overrides; completely default configuration needs no sparse record.

## Public Attrib

<a name="structatlas_1_1ui_1_1focus__navigation__options_1aea10f6a641e1699602c87f072a05a1a2"></a>

### `destinations`

```cpp
std::array<element_handle, 6> atlas::ui::focus_navigation_options::destinations {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4e2ec55c67ceb116b1552be934c9016fe7577f3/libs/ui/include/atlas/ui/focus_navigation.hpp#L37)

Direction-indexed; empty means automatic.

<a name="structatlas_1_1ui_1_1focus__navigation__options_1af5ade762dee67282f5cb0bf4ba2cd4e0"></a>

### `blocked`

```cpp
std::array<bool, 6> atlas::ui::focus_navigation_options::blocked {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4e2ec55c67ceb116b1552be934c9016fe7577f3/libs/ui/include/atlas/ui/focus_navigation.hpp#L38)

Stop that direction; cannot also supply a destination.

<a name="structatlas_1_1ui_1_1focus__navigation__options_1a81bb44137670d5b4d042ad9cec18872e"></a>

### `tab_order`

```cpp
std::int32_t atlas::ui::focus_navigation_options::tab_order = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4e2ec55c67ceb116b1552be934c9016fe7577f3/libs/ui/include/atlas/ui/focus_navigation.hpp#L39)

Ascending ordered traversal; layout order breaks ties.

<a name="structatlas_1_1ui_1_1focus__navigation__options_1af283c35d0e24a60afcb9a8da75e8da34"></a>

### `tab_stop`

```cpp
bool atlas::ui::focus_navigation_options::tab_stop =
true
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4e2ec55c67ceb116b1552be934c9016fe7577f3/libs/ui/include/atlas/ui/focus_navigation.hpp#L40)

False excludes only ordered traversal, not directional/programmatic focus.

## Public Func

<a name="structatlas_1_1ui_1_1focus__navigation__options_1a9f8e686c35f8cfea0f92f7872010bb95"></a>

### `operator==`

```cpp
bool atlas::ui::focus_navigation_options::operator==(const focus_navigation_options &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c4e2ec55c67ceb116b1552be934c9016fe7577f3/libs/ui/include/atlas/ui/focus_navigation.hpp#L42)

Exact sparse defaults.

