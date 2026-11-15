# atlas::scripting::instance_work

[Library index](library-scripting)

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/scripting/include/atlas/scripting/domain.hpp#L36)

Owned native work retains its original instance identity and weak result transport.

## Public Attrib

<a name="structatlas_1_1scripting_1_1instance__work_1a665505a000acda3d1e4695aa8e24d7e7"></a>

### `instance`

```cpp
instance_handle atlas::scripting::instance_work::instance
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/scripting/include/atlas/scripting/domain.hpp#L38)

Original instance/generation; never a Lua reference.

<a name="structatlas_1_1scripting_1_1instance__work_1afab908c68cc7d32315ddabad8e2926a2"></a>

### `work`

```cpp
work_request atlas::scripting::instance_work::work
```

[Source](https://github.com/ocarizr/atlas-ui/blob/5379a0177ce7b4cdaff8d3587663f34407fab3bd/libs/scripting/include/atlas/scripting/domain.hpp#L39)

Worker-safe values and cancellation from the originating instance.

