# atlas::ui::layout_boundaries

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/ui/include/atlas/ui/layout_boundary.hpp#L44)

At most one incoming relationship per axis; both axes share an acyclic graph.

## Public Attrib

<a name="structatlas_1_1ui_1_1layout__boundaries_1ad23478cd4505334d8da9ec82c282ace0"></a>

### `horizontal`

```cpp
std::optional<boundary_relation> atlas::ui::layout_boundaries::horizontal
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/ui/include/atlas/ui/layout_boundary.hpp#L46)

Replaces horizontal canvas-axis placement.

<a name="structatlas_1_1ui_1_1layout__boundaries_1a7bb1d8f0a2f5a56f06c6e1f57c554971"></a>

### `vertical`

```cpp
std::optional<boundary_relation> atlas::ui::layout_boundaries::vertical
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/ui/include/atlas/ui/layout_boundary.hpp#L47)

Replaces vertical canvas-axis placement.

## Public Func

<a name="structatlas_1_1ui_1_1layout__boundaries_1a2ce27a9c4acc9b4dc8560e03c69bbd60"></a>

### `operator==`

```cpp
bool atlas::ui::layout_boundaries::operator==(const layout_boundaries &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2d763ff7edf50f3be99db6e5d6d1026299b6cc26/libs/ui/include/atlas/ui/layout_boundary.hpp#L48)

Empty restores canvas policy.

