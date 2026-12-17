# atlas::ui::boundary_relation

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/ui/include/atlas/ui/layout_boundary.hpp#L33)

One directed outer-edge relation, authored on the dependent element.

## Public Attrib

<a name="structatlas_1_1ui_1_1boundary__relation_1ae231ffceaf068949b272a171d2144235"></a>

### `source`

```cpp
element_handle atlas::ui::boundary_relation::source
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/ui/include/atlas/ui/layout_boundary.hpp#L35)

Exact live sibling identity, never an unvalidated index.

<a name="structatlas_1_1ui_1_1boundary__relation_1a1ee214bb306c628cbe096f7c1cf55328"></a>

### `side`

```cpp
boundary_side atlas::ui::boundary_relation::side = boundary_side::after
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/ui/include/atlas/ui/layout_boundary.hpp#L36)

Source edge and target edge pairing.

<a name="structatlas_1_1ui_1_1boundary__relation_1a3cd7d80232d77b51421aa430033320c4"></a>

### `gap`

```cpp
float atlas::ui::boundary_relation::gap = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/ui/include/atlas/ui/layout_boundary.hpp#L37)

Finite nonnegative separation between outer margin edges.

<a name="structatlas_1_1ui_1_1boundary__relation_1a9fad4d3a29b3da82db7ffc577826b42f"></a>

### `sizing`

```cpp
boundary_sizing atlas::ui::boundary_relation::sizing = boundary_sizing::desired
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/ui/include/atlas/ui/layout_boundary.hpp#L38)

Explicit allocation policy.

<a name="structatlas_1_1ui_1_1boundary__relation_1a5a189c3e912f83d6552f7c2c88a4bc71"></a>

### `overflow`

```cpp
boundary_overflow atlas::ui::boundary_relation::overflow = boundary_overflow::allow
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/ui/include/atlas/ui/layout_boundary.hpp#L39)

Incompatible bounds policy.

## Public Func

<a name="structatlas_1_1ui_1_1boundary__relation_1a6772f8a4df74c2d7bff3d4c955473b9b"></a>

### `operator==`

```cpp
bool atlas::ui::boundary_relation::operator==(const boundary_relation &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/ec3e4f24138f3ef6764d8116118b1af512cf05a1/libs/ui/include/atlas/ui/layout_boundary.hpp#L40)

Full dependency identity.

