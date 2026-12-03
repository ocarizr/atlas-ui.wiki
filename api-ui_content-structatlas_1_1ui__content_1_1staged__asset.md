# atlas::ui_content::staged_asset

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/55199d0e8ac2eb9d03d0d6c255abffa9973ec81c/libs/ui_content/include/atlas/ui_content/instance.hpp#L18)

Control route supplied by an authored Flow graph.

Immutable buffer acquired before a private UI composition.

## Public Attrib

<a name="structatlas_1_1ui__content_1_1staged__asset_1ac5c76ef6f5415000c1b7c23b1e8f508e"></a>

### `stamp`

```cpp
streaming::read_stamp atlas::ui_content::staged_asset::stamp
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55199d0e8ac2eb9d03d0d6c255abffa9973ec81c/libs/ui_content/include/atlas/ui_content/instance.hpp#L20)

Exact mount and revision.

<a name="structatlas_1_1ui__content_1_1staged__asset_1a7052baa371bc8755ef61f3d996938fc2"></a>

### `bytes`

```cpp
std::shared_ptr<const streaming::asset_bytes> atlas::ui_content::staged_asset::bytes
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55199d0e8ac2eb9d03d0d6c255abffa9973ec81c/libs/ui_content/include/atlas/ui_content/instance.hpp#L21)

Owned delivery buffer.

