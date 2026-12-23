# runtime_literal.hpp

[Library index](library-application)

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/application/include/atlas/application/runtime_literal.hpp#L1)

Opt-in obfuscation for narrow C++ literals in shipping executables.

## Define

<a name="runtime__literal_8hpp_1a24d0a8ffb5adb57000dc007e5a599c37"></a>

### `ATLAS_RUNTIME_LITERAL`

```cpp
ATLAS_RUNTIME_LITERAL std::string{(text), sizeof(text) - 1}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/bb41a24acfd6404bda3564e9be620c2fd1287f38/libs/application/include/atlas/application/runtime_literal.hpp#L51)

Return ordinary owning text for development builds.

