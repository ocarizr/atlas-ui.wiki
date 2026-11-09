# atlas::ui::stack_slot

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/9c421606d7e0399209a2a6d62659a60ff631a101/libs/ui/include/atlas/ui/stack_layout.hpp#L36)

Shared by horizontal/vertical relationships; no paint depth is encoded here.

## Public Attrib

<a name="structatlas_1_1ui_1_1stack__slot_1aef767dd0da79484e130eef6211c88f50"></a>

### `order`

```cpp
std::int32_t atlas::ui::stack_slot::order = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c421606d7e0399209a2a6d62659a60ff631a101/libs/ui/include/atlas/ui/stack_layout.hpp#L38)

Ascending key; ties retain sibling insertion order.

<a name="structatlas_1_1ui_1_1stack__slot_1a21c2d429803375494147d4def0e6f575"></a>

### `grow`

```cpp
float atlas::ui::stack_slot::grow = 1
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c421606d7e0399209a2a6d62659a60ff631a101/libs/ui/include/atlas/ui/stack_layout.hpp#L39)

Finite nonnegative surplus weight; zero opts out.

<a name="structatlas_1_1ui_1_1stack__slot_1abf002bccd5fd57bcc015ed5dd2465beb"></a>

### `shrink`

```cpp
float atlas::ui::stack_slot::shrink = 1
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c421606d7e0399209a2a6d62659a60ff631a101/libs/ui/include/atlas/ui/stack_layout.hpp#L40)

Finite nonnegative deficit weight; zero opts out.

## Public Func

<a name="structatlas_1_1ui_1_1stack__slot_1a8cf638e1dc0cf7528051130acfaf0e99"></a>

### `operator==`

```cpp
bool atlas::ui::stack_slot::operator==(const stack_slot &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/9c421606d7e0399209a2a6d62659a60ff631a101/libs/ui/include/atlas/ui/stack_layout.hpp#L41)

Exact override/cache equality.

