# atlas::scripting::behavior_spec

[Library index](library-scripting)

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/scripting/include/atlas/scripting/domain.hpp#L29)

Bind a behavior revision to one named model context without a per-model native class.

## Public Attrib

<a name="structatlas_1_1scripting_1_1behavior__spec_1a2964f417f9288f64c5f7b2353491ad15"></a>

### `source`

```cpp
std::string atlas::scripting::behavior_spec::source
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/scripting/include/atlas/scripting/domain.hpp#L31)

Catalog identity of the behavior entry source.

<a name="structatlas_1_1scripting_1_1behavior__spec_1a3cd3a4fba89296bf46d829bc9ec34c69"></a>

### `context`

```cpp
std::string atlas::scripting::behavior_spec::context
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/scripting/include/atlas/scripting/domain.hpp#L32)

Registered ViewModel name.

<a name="structatlas_1_1scripting_1_1behavior__spec_1a3ab4d32c3ee0c5cb14ce09b89ebc7d0c"></a>

### `events`

```cpp
std::vector<event_route> atlas::scripting::behavior_spec::events {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/scripting/include/atlas/scripting/domain.hpp#L33)

Ordered authored routes retained across lifecycle edits.

<a name="structatlas_1_1scripting_1_1behavior__spec_1a08e301e4f9ca63bcd5b97f80e7902010"></a>

### `required_handlers`

```cpp
std::vector<std::string> atlas::scripting::behavior_spec::required_handlers {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/3656b046d6b2b6e6a8741e85094d4f74ba2d22ab/libs/scripting/include/atlas/scripting/domain.hpp#L34)

Direct calls admitted on load and reload.

