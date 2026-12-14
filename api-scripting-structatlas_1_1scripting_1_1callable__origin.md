# atlas::scripting::callable_origin

[Library index](library-scripting)

[Source](https://github.com/ocarizr/atlas-ui/blob/192db3dadfc62b69563d10d524f121241f141b8d/libs/scripting/include/atlas/scripting/callables.hpp#L27)

Stable namespace prefix, independent of category labels or physical module paths.

## Public Attrib

<a name="structatlas_1_1scripting_1_1callable__origin_1af19ccf00c41e5fc955d39ca16ed67f81"></a>

### `name`

```cpp
std::string atlas::scripting::callable_origin::name
```

[Source](https://github.com/ocarizr/atlas-ui/blob/192db3dadfc62b69563d10d524f121241f141b8d/libs/scripting/include/atlas/scripting/callables.hpp#L29)

IDs must begin with this prefix followed by a dot.

<a name="structatlas_1_1scripting_1_1callable__origin_1aac944b9dbb97cbfe1e0df21b7e18540d"></a>

### `kind`

```cpp
callable_origin_kind atlas::scripting::callable_origin::kind = callable_origin_kind::project
```

[Source](https://github.com/ocarizr/atlas-ui/blob/192db3dadfc62b69563d10d524f121241f141b8d/libs/scripting/include/atlas/scripting/callables.hpp#L30)

Discovery/inspector grouping.

## Public Func

<a name="structatlas_1_1scripting_1_1callable__origin_1ab271227c5493b140828f298853e1b093"></a>

### `operator==`

```cpp
bool atlas::scripting::callable_origin::operator==(const callable_origin &) const =default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/192db3dadfc62b69563d10d524f121241f141b8d/libs/scripting/include/atlas/scripting/callables.hpp#L31)

Exact owner identity.

