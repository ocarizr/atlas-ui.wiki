# atlas::scripting::callable_work

[Library index](library-scripting)

[Source](https://github.com/ocarizr/atlas-ui/blob/b661158bfe7bf61b47b2c0bb216a7e8f5484227f/libs/scripting/include/atlas/scripting/callables.hpp#L154)

CPU workers receive owned values and an existing generation-safe completion mailbox.

## Public Attrib

<a name="structatlas_1_1scripting_1_1callable__work_1a6c05a4d46ec289a0f5b2ebf7c6975e63"></a>

### `source`

```cpp
callable_binding atlas::scripting::callable_work::source
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b661158bfe7bf61b47b2c0bb216a7e8f5484227f/libs/scripting/include/atlas/scripting/callables.hpp#L156)

Originating action and bound context.

<a name="structatlas_1_1scripting_1_1callable__work_1a850a394392dccd26eafd5ca8b802399a"></a>

### `work`

```cpp
work_request atlas::scripting::callable_work::work
```

[Source](https://github.com/ocarizr/atlas-ui/blob/b661158bfe7bf61b47b2c0bb216a7e8f5484227f/libs/scripting/include/atlas/scripting/callables.hpp#L157)

Complete from a worker without entering Lua or UI state.

