# runtime_literal.hpp

[Library index](library-application)

[Source](https://github.com/ocarizr/atlas-ui/blob/53820064096eec02bdbd90111246a8b956312013/libs/application/include/atlas/application/runtime_literal.hpp#L1)

Opt-in obfuscation for narrow C++ literals in shipping executables.

## Define

<a name="runtime__literal_8hpp_1a24d0a8ffb5adb57000dc007e5a599c37"></a>

### `ATLAS_RUNTIME_LITERAL`

```cpp
ATLAS_RUNTIME_LITERAL std::string{(text), sizeof(text) - 1}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/53820064096eec02bdbd90111246a8b956312013/libs/application/include/atlas/application/runtime_literal.hpp#L51)

Return ordinary owning text for development builds.

