# atlas::ui_mvvm::binding_definition

[Library index](library-ui_mvvm)

[Source](https://github.com/ocarizr/atlas-ui/blob/a2a5fd84747ff6a57d8fceab930b086d27da5fd5/libs/ui_mvvm/include/atlas/ui_mvvm/binding_session.hpp#L19)

Data-oriented binding descriptor for future UI XML/editor authoring.

## Public Attrib

<a name="structatlas_1_1ui__mvvm_1_1binding__definition_1a11a054a6590ecc353db6aaced5f9f366"></a>

### `source`

```cpp
std::string atlas::ui_mvvm::binding_definition::source
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a2a5fd84747ff6a57d8fceab930b086d27da5fd5/libs/ui_mvvm/include/atlas/ui_mvvm/binding_session.hpp#L21)

Field name resolved once against the selected schema.

<a name="structatlas_1_1ui__mvvm_1_1binding__definition_1aab68a629466337c0bffee6c55e5d59ff"></a>

### `target`

```cpp
ui::property atlas::ui_mvvm::binding_definition::target
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a2a5fd84747ff6a57d8fceab930b086d27da5fd5/libs/ui_mvvm/include/atlas/ui_mvvm/binding_session.hpp#L22)

Built-in property on the separately resolved UI element.

<a name="structatlas_1_1ui__mvvm_1_1binding__definition_1a5dd694b8a1352fea564bb6ab1e12e3c8"></a>

### `mode`

```cpp
binding_mode atlas::ui_mvvm::binding_definition::mode = binding_mode::one_way
```

[Source](https://github.com/ocarizr/atlas-ui/blob/a2a5fd84747ff6a57d8fceab930b086d27da5fd5/libs/ui_mvvm/include/atlas/ui_mvvm/binding_session.hpp#L23)

Direction contract.

