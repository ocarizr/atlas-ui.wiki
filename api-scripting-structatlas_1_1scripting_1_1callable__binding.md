# atlas::scripting::callable_binding

[Library index](library-scripting)

[Source](https://github.com/ocarizr/atlas-ui/blob/450d6106a2294cef741ac75336838cf15ebc423e/libs/scripting/include/atlas/scripting/callables.hpp#L77)

One domain, registration generation and bound model context; no Lua pointers escape.

## Public Attrib

<a name="structatlas_1_1scripting_1_1callable__binding_1abb6d30eec40d1468e015dfae8d6ee49a"></a>

### `domain`

```cpp
std::uint64_t atlas::scripting::callable_binding::domain = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/450d6106a2294cef741ac75336838cf15ebc423e/libs/scripting/include/atlas/scripting/callables.hpp#L79)

Exact domain owner identity.

<a name="structatlas_1_1scripting_1_1callable__binding_1aa5ec2665e6d28c9b33232999014e7bff"></a>

### `sequence`

```cpp
std::uint64_t atlas::scripting::callable_binding::sequence = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/450d6106a2294cef741ac75336838cf15ebc423e/libs/scripting/include/atlas/scripting/callables.hpp#L80)

Stable registration slot.

<a name="structatlas_1_1scripting_1_1callable__binding_1ad553dc76afa3f14a1994938702d7ae37"></a>

### `generation`

```cpp
std::uint64_t atlas::scripting::callable_binding::generation = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/450d6106a2294cef741ac75336838cf15ebc423e/libs/scripting/include/atlas/scripting/callables.hpp#L81)

Registration lifetime.

<a name="structatlas_1_1scripting_1_1callable__binding_1a884caa5e752f63d2d822fa44f6ca7b15"></a>

### `context`

```cpp
std::uint64_t atlas::scripting::callable_binding::context = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/450d6106a2294cef741ac75336838cf15ebc423e/libs/scripting/include/atlas/scripting/callables.hpp#L82)

Exact bound model context.

## Public Func

<a name="structatlas_1_1scripting_1_1callable__binding_1a26cd9b742e0369404303e572a3e5ea59"></a>

### `operator==`

```cpp
bool atlas::scripting::callable_binding::operator==(const callable_binding &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/450d6106a2294cef741ac75336838cf15ebc423e/libs/scripting/include/atlas/scripting/callables.hpp#L83)

Reject every stale component.

