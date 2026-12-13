# atlas::ui_content::presentation_options

[Library index](library-ui_content)

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/ui_content/include/atlas/ui_content/document.hpp#L156)

Authored presentation type independent of transient views or graph node identities.

## Public Attrib

<a name="structatlas_1_1ui__content_1_1presentation__options_1a0afd30f897ee457a4b9e171e3bc7918a"></a>

### `type`

```cpp
assets::asset_type atlas::ui_content::presentation_options::type = assets::asset_type::ui
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/ui_content/include/atlas/ui_content/document.hpp#L158)

Legacy UI remains valid and unchanged.

<a name="structatlas_1_1ui__content_1_1presentation__options_1a6ea4f670fdb8aa6a34fb7b78b4a0671b"></a>

### `popup`

```cpp
popup_policy atlas::ui_content::presentation_options::popup {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/ui_content/include/atlas/ui_content/document.hpp#L159)

Meaningful only for explicit popup assets.

## Public Func

<a name="structatlas_1_1ui__content_1_1presentation__options_1a705a7bbae05ba24c5d5a853e64b5f613"></a>

### `operator==`

```cpp
bool atlas::ui_content::presentation_options::operator==(const presentation_options &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/03328e66a1d06d9278607a8f0479f5150c2f9386/libs/ui_content/include/atlas/ui_content/document.hpp#L160)

Source/prepared equivalence.

