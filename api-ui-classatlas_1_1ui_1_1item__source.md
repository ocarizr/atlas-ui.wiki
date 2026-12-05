# atlas::ui::item_source

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/04f54e94794f83d9316894f866ff911998a126c1/libs/ui/include/atlas/ui/virtual_source.hpp#L24)

Thread-safe immutable input; implementations must not access storage or mutate widgets.

## Public Func

<a name="classatlas_1_1ui_1_1item__source_1a950cae8128cddd219cd43be4539810f5"></a>

### `~item_source`

```cpp
virtual atlas::ui::item_source::~item_source()=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/04f54e94794f83d9316894f866ff911998a126c1/libs/ui/include/atlas/ui/virtual_source.hpp#L27)

Retain through every joined metadata operation.

<a name="classatlas_1_1ui_1_1item__source_1ac92024fd3e2bf153be181e0d9cd165fe"></a>

### `count`

```cpp
virtual std::size_t atlas::ui::item_source::count() const noexcept=0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/04f54e94794f83d9316894f866ff911998a126c1/libs/ui/include/atlas/ui/virtual_source.hpp#L28)

Logical count, not realized count.

<a name="classatlas_1_1ui_1_1item__source_1a0418d393c5599895e1a09ed76557e243"></a>

### `extent`

```cpp
virtual float atlas::ui::item_source::extent() const noexcept=0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/04f54e94794f83d9316894f866ff911998a126c1/libs/ui/include/atlas/ui/virtual_source.hpp#L29)

Finite exact total logical height.

<a name="classatlas_1_1ui_1_1item__source_1a3173d8a570dfe85999e3da734073d832"></a>

### `item`

```cpp
virtual logical_item atlas::ui::item_source::item(std::size_t index) const =0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/04f54e94794f83d9316894f866ff911998a126c1/libs/ui/include/atlas/ui/virtual_source.hpp#L30)

Checked logical index lookup.

<a name="classatlas_1_1ui_1_1item__source_1a2e5c5d46c18cc112111a43ab049d8e94"></a>

### `find`

```cpp
virtual std::optional< std::size_t > atlas::ui::item_source::find(item_key key) const =0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/04f54e94794f83d9316894f866ff911998a126c1/libs/ui/include/atlas/ui/virtual_source.hpp#L31)

Stable-key lookup.

<a name="classatlas_1_1ui_1_1item__source_1a60ec09bd4935ef3b9c8f2a582fb86b63"></a>

### `locate`

```cpp
virtual std::size_t atlas::ui::item_source::locate(float position) const =0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/04f54e94794f83d9316894f866ff911998a126c1/libs/ui/include/atlas/ui/virtual_source.hpp#L32)

First row whose end exceeds position.

