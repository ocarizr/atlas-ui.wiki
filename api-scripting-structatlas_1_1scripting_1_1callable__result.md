# atlas::scripting::callable_result

[Library index](library-scripting)

[Source](https://github.com/ocarizr/atlas-ui/blob/6f501187ce6b1972547d828204dc906766353e04/libs/scripting/include/atlas/scripting/callables.hpp#L161)

Completion reports are accepted only on the owner in deterministic context/request order.

## Public Attrib

<a name="structatlas_1_1scripting_1_1callable__result_1a59d36c372a4222186e7bc87b9b2d83f9"></a>

### `source`

```cpp
callable_binding atlas::scripting::callable_result::source
```

[Source](https://github.com/ocarizr/atlas-ui/blob/6f501187ce6b1972547d828204dc906766353e04/libs/scripting/include/atlas/scripting/callables.hpp#L163)

Exact originating registration generation.

<a name="structatlas_1_1scripting_1_1callable__result_1a876bc4ee3dcf3db2625ab8ee60fcd115"></a>

### `request`

```cpp
std::uint64_t atlas::scripting::callable_result::request = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/6f501187ce6b1972547d828204dc906766353e04/libs/scripting/include/atlas/scripting/callables.hpp#L164)

Context-local work identity.

<a name="structatlas_1_1scripting_1_1callable__result_1a5efd55fed9e301a1b8e128816462286a"></a>

### `success`

```cpp
bool atlas::scripting::callable_result::success = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/6f501187ce6b1972547d828204dc906766353e04/libs/scripting/include/atlas/scripting/callables.hpp#L165)

Explicit worker completion outcome.

<a name="structatlas_1_1scripting_1_1callable__result_1a5efee53d52b901f016e794e7f7f10e33"></a>

### `values`

```cpp
std::vector<mvvm::value> atlas::scripting::callable_result::values
```

[Source](https://github.com/ocarizr/atlas-ui/blob/6f501187ce6b1972547d828204dc906766353e04/libs/scripting/include/atlas/scripting/callables.hpp#L166)

Owned scalar transport for later owner-phase handling.

