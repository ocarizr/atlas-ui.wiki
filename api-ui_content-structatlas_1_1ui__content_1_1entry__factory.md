# atlas::ui_content::entry_factory

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L110)

Create fresh state once; refresh must only prepare values in the supplied draft.

## Public Attrib

<a name="structatlas_1_1ui__content_1_1entry__factory_1a27e8f07da45c1e6bac44ee0c0013d53f"></a>

### `create`

```cpp
std::function<void(entry_context&)> atlas::ui_content::entry_factory::create {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L112)

Owner-only nested construction and RAII.

<a name="structatlas_1_1ui__content_1_1entry__factory_1ab43b273e0660bae1bbf9f23bdfe889fb"></a>

### `refresh`

```cpp
std::function<void(entry_context&)> atlas::ui_content::entry_factory::refresh {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/ui_content/include/atlas/ui_content/item_generation.hpp#L113)

Pure captured-data to draft-tree update.

