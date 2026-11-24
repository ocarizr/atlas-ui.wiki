# atlas::ui_content::prepared_dependency

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/ui_content/include/atlas/ui_content/prepared.hpp#L11)

Exact authored revision required in the runtime catalog.

## Public Attrib

<a name="structatlas_1_1ui__content_1_1prepared__dependency_1aa5fdd50e5f74e80eab1b9220ec5716dc"></a>

### `source`

```cpp
assets::asset_ref atlas::ui_content::prepared_dependency::source
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/ui_content/include/atlas/ui_content/prepared.hpp#L13)

Stable typed identity.

<a name="structatlas_1_1ui__content_1_1prepared__dependency_1a1b23fda960544b9bfeb8aa5331ea3dd0"></a>

### `revision`

```cpp
std::uint64_t atlas::ui_content::prepared_dependency::revision = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/ui_content/include/atlas/ui_content/prepared.hpp#L14)

Positive authored revision.

## Public Func

<a name="structatlas_1_1ui__content_1_1prepared__dependency_1aee8f98b16c041302575c9767a25fd656"></a>

### `operator==`

```cpp
bool atlas::ui_content::prepared_dependency::operator==(const prepared_dependency &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/c7aafda8e7bdfc6260655d579e9891ed408e790b/libs/ui_content/include/atlas/ui_content/prepared.hpp#L15)

Exact revision match.

