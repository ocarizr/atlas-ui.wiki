# atlas::ui::layout_constraints

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/122daf2893822ef647d503b7cd788f3e9399b112/libs/ui/include/atlas/ui/layout_types.hpp#L40)

Border-size bounds; only maxima may use positive infinity.

## Public Attrib

<a name="structatlas_1_1ui_1_1layout__constraints_1adc67dd1dd5b144e2799a1e0242654369"></a>

### `minimum`

```cpp
layout_extent atlas::ui::layout_constraints::minimum {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/122daf2893822ef647d503b7cd788f3e9399b112/libs/ui/include/atlas/ui/layout_types.hpp#L42)

Finite lower bound on each axis.

<a name="structatlas_1_1ui_1_1layout__constraints_1a7b027abbff18783408515fd3b3338cd0"></a>

### `maximum`

```cpp
layout_extent atlas::ui::layout_constraints::maximum {std::numeric_limits<float>::infinity(),
                          std::numeric_limits<float>::infinity()}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/122daf2893822ef647d503b7cd788f3e9399b112/libs/ui/include/atlas/ui/layout_types.hpp#L43)

Unbounded by default.

## Public Func

<a name="structatlas_1_1ui_1_1layout__constraints_1ac881dcd8bb068a23867d1a8e33bdb762"></a>

### `operator==`

```cpp
bool atlas::ui::layout_constraints::operator==(const layout_constraints &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/122daf2893822ef647d503b7cd788f3e9399b112/libs/ui/include/atlas/ui/layout_types.hpp#L45)

Compare both bounds.

