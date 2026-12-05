# atlas::accessibility::node

[Library index](library-accessibility)

[Source](https://github.com/ocarizr/atlas-ui/blob/2a63e3965b84dbcd2c850a4f90120e6f6d9abbb3/libs/accessibility/include/atlas/accessibility/channel.hpp#L49)

Immutable publication value; no callbacks or native handles.

## Public Attrib

<a name="structatlas_1_1accessibility_1_1node_1a5ed5dccfb151b00015869830e6a55077"></a>

### `id`

```cpp
identity atlas::accessibility::node::id
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2a63e3965b84dbcd2c850a4f90120e6f6d9abbb3/libs/accessibility/include/atlas/accessibility/channel.hpp#L51)

Stable generation-safe identity.

<a name="structatlas_1_1accessibility_1_1node_1a7bcc32a4c0dae626ca40f3c285d18671"></a>

### `parent`

```cpp
identity atlas::accessibility::node::parent
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2a63e3965b84dbcd2c850a4f90120e6f6d9abbb3/libs/accessibility/include/atlas/accessibility/channel.hpp#L52)

Empty for a semantic root.

<a name="structatlas_1_1accessibility_1_1node_1a988ed6e6d213f3321d2b0901a34c7cf9"></a>

### `kind`

```cpp
role atlas::accessibility::node::kind = role::group
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2a63e3965b84dbcd2c850a4f90120e6f6d9abbb3/libs/accessibility/include/atlas/accessibility/channel.hpp#L53)

Exposed meaning.

<a name="structatlas_1_1accessibility_1_1node_1a016e2c042c373b534a0efc1e44ed21d1"></a>

### `name`

```cpp
std::string atlas::accessibility::node::name
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2a63e3965b84dbcd2c850a4f90120e6f6d9abbb3/libs/accessibility/include/atlas/accessibility/channel.hpp#L54)

Resolved accessible name in UTF-8.

<a name="structatlas_1_1accessibility_1_1node_1aceef07b2308ee0f57456634f760f01b2"></a>

### `description`

```cpp
std::string atlas::accessibility::node::description {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2a63e3965b84dbcd2c850a4f90120e6f6d9abbb3/libs/accessibility/include/atlas/accessibility/channel.hpp#L55)

Additional help, not repeated caption.

<a name="structatlas_1_1accessibility_1_1node_1a2e1bc2f5749131bb698948a2e3aaf4c7"></a>

### `value`

```cpp
std::string atlas::accessibility::node::value {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2a63e3965b84dbcd2c850a4f90120e6f6d9abbb3/libs/accessibility/include/atlas/accessibility/channel.hpp#L56)

Resolved read-only value.

<a name="structatlas_1_1accessibility_1_1node_1a10dfffd3ee5302f53165fde469c89806"></a>

### `bounds`

```cpp
rectangle atlas::accessibility::node::bounds {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2a63e3965b84dbcd2c850a4f90120e6f6d9abbb3/libs/accessibility/include/atlas/accessibility/channel.hpp#L57)

Physical screen bounds.

<a name="structatlas_1_1accessibility_1_1node_1a7531b8535d41b8133700fffe97273d3d"></a>

### `enabled`

```cpp
bool atlas::accessibility::node::enabled = true
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2a63e3965b84dbcd2c850a4f90120e6f6d9abbb3/libs/accessibility/include/atlas/accessibility/channel.hpp#L58)

Disabled elements remain discoverable.

<a name="structatlas_1_1accessibility_1_1node_1aa3ec02af33c2d95e8055d261a6828120"></a>

### `offscreen`

```cpp
bool atlas::accessibility::node::offscreen = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2a63e3965b84dbcd2c850a4f90120e6f6d9abbb3/libs/accessibility/include/atlas/accessibility/channel.hpp#L59)

Fully clipped or outside viewport.

<a name="structatlas_1_1accessibility_1_1node_1a866ef6df0c04f7a4a41a74abc64f229f"></a>

### `focusable`

```cpp
bool atlas::accessibility::node::focusable = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2a63e3965b84dbcd2c850a4f90120e6f6d9abbb3/libs/accessibility/include/atlas/accessibility/channel.hpp#L60)

Supports focus requests.

<a name="structatlas_1_1accessibility_1_1node_1a64ea3aa2d44f61a7ba0ea8dd5d3da454"></a>

### `focused`

```cpp
bool atlas::accessibility::node::focused = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2a63e3965b84dbcd2c850a4f90120e6f6d9abbb3/libs/accessibility/include/atlas/accessibility/channel.hpp#L61)

Actual owner input focus.

<a name="structatlas_1_1accessibility_1_1node_1a749712414cce2681e01a2211a6825d39"></a>

### `selected`

```cpp
bool atlas::accessibility::node::selected = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2a63e3965b84dbcd2c850a4f90120e6f6d9abbb3/libs/accessibility/include/atlas/accessibility/channel.hpp#L62)

Selection independent of focus.

<a name="structatlas_1_1accessibility_1_1node_1ad59ef3a32b97b751abdad4d3959f3667"></a>

### `checked`

```cpp
bool atlas::accessibility::node::checked = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2a63e3965b84dbcd2c850a4f90120e6f6d9abbb3/libs/accessibility/include/atlas/accessibility/channel.hpp#L63)

Checkbox state.

<a name="structatlas_1_1accessibility_1_1node_1a6ef65fac1949f316e7524bd5516eaf08"></a>

### `invoke`

```cpp
bool atlas::accessibility::node::invoke = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2a63e3965b84dbcd2c850a4f90120e6f6d9abbb3/libs/accessibility/include/atlas/accessibility/channel.hpp#L64)

Supports semantic activation.

<a name="structatlas_1_1accessibility_1_1node_1ab43c3778460e3886d1b9a0018aaacbac"></a>

### `select`

```cpp
bool atlas::accessibility::node::select = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2a63e3965b84dbcd2c850a4f90120e6f6d9abbb3/libs/accessibility/include/atlas/accessibility/channel.hpp#L65)

Supports selection requests.

<a name="structatlas_1_1accessibility_1_1node_1a82a01aebadeb77f9904a6c93be499b21"></a>

### `reveal`

```cpp
bool atlas::accessibility::node::reveal = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2a63e3965b84dbcd2c850a4f90120e6f6d9abbb3/libs/accessibility/include/atlas/accessibility/channel.hpp#L66)

Supports ensure-visible requests.

<a name="structatlas_1_1accessibility_1_1node_1ad209ce5646c4585334fc14f76d7a7fa7"></a>

### `number`

```cpp
double atlas::accessibility::node::number = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2a63e3965b84dbcd2c850a4f90120e6f6d9abbb3/libs/accessibility/include/atlas/accessibility/channel.hpp#L67)

Read-only numeric value for a slider.

<a name="structatlas_1_1accessibility_1_1node_1a0c57139ae44e42d9e3d72e0bb80afa4a"></a>

### `minimum`

```cpp
double atlas::accessibility::node::minimum = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2a63e3965b84dbcd2c850a4f90120e6f6d9abbb3/libs/accessibility/include/atlas/accessibility/channel.hpp#L68)

Finite lower bound.

<a name="structatlas_1_1accessibility_1_1node_1a7463426daf4b83579a6ce2ef7dc35cd6"></a>

### `maximum`

```cpp
double atlas::accessibility::node::maximum = 1
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2a63e3965b84dbcd2c850a4f90120e6f6d9abbb3/libs/accessibility/include/atlas/accessibility/channel.hpp#L69)

Finite upper bound.

<a name="structatlas_1_1accessibility_1_1node_1a533fbdc56f7821a9ba1a8e1ff6021625"></a>

### `clip`

```cpp
rectangle atlas::accessibility::node::clip {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2a63e3965b84dbcd2c850a4f90120e6f6d9abbb3/libs/accessibility/include/atlas/accessibility/channel.hpp#L70)

Optional physical clip for point queries.

<a name="structatlas_1_1accessibility_1_1node_1a8ef02a90610b13d9be8d5536fd740db4"></a>

### `clipped`

```cpp
bool atlas::accessibility::node::clipped = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2a63e3965b84dbcd2c850a4f90120e6f6d9abbb3/libs/accessibility/include/atlas/accessibility/channel.hpp#L71)

Whether a clipping rectangle is supplied.

## Public Func

<a name="structatlas_1_1accessibility_1_1node_1a3c8cae1187b2aba3f3e547abf54ea8a2"></a>

### `operator==`

```cpp
bool atlas::accessibility::node::operator==(const node &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2a63e3965b84dbcd2c850a4f90120e6f6d9abbb3/libs/accessibility/include/atlas/accessibility/channel.hpp#L72)

Complete change detection.

