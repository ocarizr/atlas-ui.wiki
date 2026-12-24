# atlas::scripting::condition_node

[Library index](library-scripting)

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/scripting/include/atlas/scripting/callables.hpp#L124)

A bound leaf or an AND group; negation applies only to successfully evaluated values.

## Public Attrib

<a name="structatlas_1_1scripting_1_1condition__node_1a160aa93198f23d94cc572c75e37b6f85"></a>

### `binding`

```cpp
callable_binding atlas::scripting::condition_node::binding {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/scripting/include/atlas/scripting/callables.hpp#L126)

Nonzero sequence selects a leaf; zero selects a group.

<a name="structatlas_1_1scripting_1_1condition__node_1afd52137abbbcba852a1bbe6c09f79e37"></a>

### `arguments`

```cpp
std::vector<mvvm::value> atlas::scripting::condition_node::arguments {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/scripting/include/atlas/scripting/callables.hpp#L127)

Authored scalar inputs for a leaf.

<a name="structatlas_1_1scripting_1_1condition__node_1a43c291e7afdb36ba9a05c467ff0db124"></a>

### `children`

```cpp
std::vector<condition_node> atlas::scripting::condition_node::children {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/scripting/include/atlas/scripting/callables.hpp#L128)

Ordered children for an AND group.

<a name="structatlas_1_1scripting_1_1condition__node_1a30e19e7a3348f870cf51a1c7c2627e71"></a>

### `negate`

```cpp
bool atlas::scripting::condition_node::negate = false
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/scripting/include/atlas/scripting/callables.hpp#L129)

Never invert errors or unresolved bindings into permission.

