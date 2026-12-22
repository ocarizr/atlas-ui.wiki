# atlas::scripting::script_diagnostics_options

[Library index](library-scripting)

[Source](https://github.com/ocarizr/atlas-ui/blob/7835cb394208bcf116ec4aa66f5c896ce618cc91/libs/scripting/include/atlas/scripting/diagnostics.hpp#L11)

Expose diagnostics only when a composition root opts in for its session or domain.

## Public Attrib

<a name="structatlas_1_1scripting_1_1script__diagnostics__options_1a40d32cc9df08014a3d20dec949bf2e6c"></a>

### `enabled`

```cpp
bool atlas::scripting::script_diagnostics_options::enabled = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/7835cb394208bcf116ec4aa66f5c896ce618cc91/libs/scripting/include/atlas/scripting/diagnostics.hpp#L13)

Install the diagnostic table in behavior environments.

<a name="structatlas_1_1scripting_1_1script__diagnostics__options_1ae13596675cb66dd14a5b10f1e2db474a"></a>

### `metrics`

```cpp
std::shared_ptr<diagnostics::metrics> atlas::scripting::script_diagnostics_options::metrics {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/7835cb394208bcf116ec4aa66f5c896ce618cc91/libs/scripting/include/atlas/scripting/diagnostics.hpp#L14)

Optional bounded numeric registry.

