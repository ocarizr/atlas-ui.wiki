# atlas::ui::drop_request

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui/include/atlas/ui/drag_drop.hpp#L100)

An application transaction receives this data after event dispatch, before confirmation.

## Public Attrib

<a name="structatlas_1_1ui_1_1drop__request_1a6bd49a790e48f2aa7c38344c188bae6a"></a>

### `transfer`

```cpp
std::uint64_t atlas::ui::drop_request::transfer = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui/include/atlas/ui/drag_drop.hpp#L102)

Exact ticket required by resolve.

<a name="structatlas_1_1ui_1_1drop__request_1a7c9f92cbe465e6f79423ebc523919fc2"></a>

### `source`

```cpp
element_handle atlas::ui::drop_request::source
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui/include/atlas/ui/drag_drop.hpp#L103)

Stable identity at admission.

<a name="structatlas_1_1ui_1_1drop__request_1adeb18f40d8dc2699deb07bd340d577b7"></a>

### `target`

```cpp
element_handle atlas::ui::drop_request::target
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui/include/atlas/ui/drag_drop.hpp#L104)

Destination identity at admission.

<a name="structatlas_1_1ui_1_1drop__request_1ac9de663c0d7e4c2fc963e9f4abdac804"></a>

### `payload`

```cpp
drag_payload atlas::ui::drop_request::payload
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui/include/atlas/ui/drag_drop.hpp#L105)

Keeps values alive through asynchronous preparation.

<a name="structatlas_1_1ui_1_1drop__request_1a09f054134ab46aea37d57b5a54bd100f"></a>

### `operation`

```cpp
drag_operation atlas::ui::drop_request::operation = drag_operation::none
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cbd03b6caab2a11a75801751140d20e0d3652a63/libs/ui/include/atlas/ui/drag_drop.hpp#L106)

Never silently changed on confirmation.

