# atlas::input::binding

[Library index](library-input)

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/input/include/atlas/input/input_system.hpp#L58)

Several bindings can compose one action without tying it to keyboard/mouse.

## Public Attrib

<a name="structatlas_1_1input_1_1binding_1aac5a99cf4e347252d582bb29e7f0ebe8"></a>

### `action`

```cpp
action_id atlas::input::binding::action
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/input/include/atlas/input/input_system.hpp#L60)

Existing action identity.

<a name="structatlas_1_1input_1_1binding_1ad56a9aedd11dbe639482319aff83fad5"></a>

### `control`

```cpp
control_binding atlas::input::binding::control
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/input/include/atlas/input/input_system.hpp#L61)

Device/control match.

<a name="structatlas_1_1input_1_1binding_1a94ec1dd77f6d20358f61896f74732b16"></a>

### `modifier`

```cpp
std::shared_ptr<const value_modifier> atlas::input::binding::modifier {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/input/include/atlas/input/input_system.hpp#L62)

Optional per-control transformation.

<a name="structatlas_1_1input_1_1binding_1a24af44e1916c4a6b2fb7f84ca760d1ca"></a>

### `consume`

```cpp
bool atlas::input::binding::consume = true
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/input/include/atlas/input/input_system.hpp#L63)

Claim this control against lower-priority contexts.

<a name="structatlas_1_1input_1_1binding_1afd40cc2397e59f3517c514c8728cce4b"></a>

### `device`

```cpp
std::uint64_t atlas::input::binding::device = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/input/include/atlas/input/input_system.hpp#L64)

Zero matches any device instance in the family.

<a name="structatlas_1_1input_1_1binding_1ae721f3511c0e98ab7caefa95c5399622"></a>

### `source`

```cpp
std::uint64_t atlas::input::binding::source = 0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b3a61340cd7509d2175cb68c56cefc16cfec94ac/libs/input/include/atlas/input/input_system.hpp#L65)

Zero matches any source.

