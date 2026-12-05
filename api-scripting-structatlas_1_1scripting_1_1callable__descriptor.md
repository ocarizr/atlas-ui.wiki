# atlas::scripting::callable_descriptor

[Library index](library-scripting)

[Source](https://github.com/ocarizr/atlas-ui/blob/2a63e3965b84dbcd2c850a4f90120e6f6d9abbb3/libs/scripting/include/atlas/scripting/callables.hpp#L59)

Inspector-visible schema shared by native callbacks and registered Lua functions.

## Public Attrib

<a name="structatlas_1_1scripting_1_1callable__descriptor_1aa7840055768f22875c50cdd123399457"></a>

### `id`

```cpp
std::string atlas::scripting::callable_descriptor::id
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2a63e3965b84dbcd2c850a4f90120e6f6d9abbb3/libs/scripting/include/atlas/scripting/callables.hpp#L61)

Stable namespaced identity; not a display caption.

<a name="structatlas_1_1scripting_1_1callable__descriptor_1ab6d658fb49bbd3ef8d04c69c04e52fe3"></a>

### `label`

```cpp
std::string atlas::scripting::callable_descriptor::label
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2a63e3965b84dbcd2c850a4f90120e6f6d9abbb3/libs/scripting/include/atlas/scripting/callables.hpp#L62)

Human-readable inspector caption.

<a name="structatlas_1_1scripting_1_1callable__descriptor_1aca45060a929f44798f604c3b323750d5"></a>

### `category`

```cpp
std::string atlas::scripting::callable_descriptor::category
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2a63e3965b84dbcd2c850a4f90120e6f6d9abbb3/libs/scripting/include/atlas/scripting/callables.hpp#L63)

Presentation grouping, independent of identity.

<a name="structatlas_1_1scripting_1_1callable__descriptor_1a21db03d9b9d508dec37c90093f6631af"></a>

### `parameters`

```cpp
std::vector<callable_parameter> atlas::scripting::callable_descriptor::parameters {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2a63e3965b84dbcd2c850a4f90120e6f6d9abbb3/libs/scripting/include/atlas/scripting/callables.hpp#L64)

At most 32 scalar parameters.

<a name="structatlas_1_1scripting_1_1callable__descriptor_1a4a42a3276f29be7d8c22901e08a87c34"></a>

### `kind`

```cpp
callable_kind atlas::scripting::callable_descriptor::kind = callable_kind::action
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2a63e3965b84dbcd2c850a4f90120e6f6d9abbb3/libs/scripting/include/atlas/scripting/callables.hpp#L65)

Supplied by registration API/table.

## Public Func

<a name="structatlas_1_1scripting_1_1callable__descriptor_1a477f13a40de49b3b2cf2ed9808baea33"></a>

### `operator==`

```cpp
bool atlas::scripting::callable_descriptor::operator==(const callable_descriptor &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/2a63e3965b84dbcd2c850a4f90120e6f6d9abbb3/libs/scripting/include/atlas/scripting/callables.hpp#L66)

Strict reload equivalence.

