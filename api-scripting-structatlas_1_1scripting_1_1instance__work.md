# atlas::scripting::instance_work

[Library index](library-scripting)

[Source](https://github.com/ocarizr/atlas-ui/blob/55feba90698698f386e781d1de484023a2aa6a62/libs/scripting/include/atlas/scripting/domain.hpp#L47)

Owned native work retains its original instance identity and weak result transport.

## Public Attrib

<a name="structatlas_1_1scripting_1_1instance__work_1a665505a000acda3d1e4695aa8e24d7e7"></a>

### `instance`

```cpp
instance_handle atlas::scripting::instance_work::instance
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55feba90698698f386e781d1de484023a2aa6a62/libs/scripting/include/atlas/scripting/domain.hpp#L49)

Original instance/generation; never a Lua reference.

<a name="structatlas_1_1scripting_1_1instance__work_1afab908c68cc7d32315ddabad8e2926a2"></a>

### `work`

```cpp
work_request atlas::scripting::instance_work::work
```

[Source](https://github.com/ocarizr/atlas-ui/blob/55feba90698698f386e781d1de484023a2aa6a62/libs/scripting/include/atlas/scripting/domain.hpp#L50)

Worker-safe values and cancellation from the originating instance.

