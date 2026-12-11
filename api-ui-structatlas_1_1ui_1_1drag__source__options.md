# atlas::ui::drag_source_options

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/48a0f000e111d385fa872c55531a080f623f5bf8/libs/ui/include/atlas/ui/drag_drop.hpp#L61)

Quiescent source configuration; absent payload lets a prepare handler supply one.

## Public Attrib

<a name="structatlas_1_1ui_1_1drag__source__options_1a94f1d0111195c6e8ddc689c616ff4854"></a>

### `payload`

```cpp
drag_payload atlas::ui::drag_source_options::payload {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/48a0f000e111d385fa872c55531a080f623f5bf8/libs/ui/include/atlas/ui/drag_drop.hpp#L63)

Reused immutable offer, or dynamically supplied data.

<a name="structatlas_1_1ui_1_1drag__source__options_1ab23d13673d011955e3d2c086502778e8"></a>

### `operations`

```cpp
drag_operations atlas::ui::drag_source_options::operations = drag_operations::copy
```

[Source](https://github.com/ocarizr/atlas-ui/blob/48a0f000e111d385fa872c55531a080f623f5bf8/libs/ui/include/atlas/ui/drag_drop.hpp#L64)

Source capabilities.

<a name="structatlas_1_1ui_1_1drag__source__options_1ac004b0d7a9fa8e4f177ae1a2088bcf29"></a>

### `threshold`

```cpp
float atlas::ui::drag_source_options::threshold = 4
```

[Source](https://github.com/ocarizr/atlas-ui/blob/48a0f000e111d385fa872c55531a080f623f5bf8/libs/ui/include/atlas/ui/drag_drop.hpp#L65)

Logical-unit pointer travel before capture changes ownership.

