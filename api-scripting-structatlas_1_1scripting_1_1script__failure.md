# atlas::scripting::script_failure

[Library index](library-scripting)

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/scripting/include/atlas/scripting/session.hpp#L36)

Allocation-free cause copied before restoring the shared interpreter.

## Public Attrib

<a name="structatlas_1_1scripting_1_1script__failure_1a4f57cd8b32f698a3fd2aa205466c5fa7"></a>

### `code`

```cpp
script_error atlas::scripting::script_failure::code = script_error::host
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/scripting/include/atlas/scripting/session.hpp#L38)

Primary origin.

<a name="structatlas_1_1scripting_1_1script__failure_1a840207338365b20ad0eaf8270c4c35fc"></a>

### `service`

```cpp
service_error atlas::scripting::script_failure::service = service_error::failed
```

[Source](https://github.com/ocarizr/atlas-ui/blob/cb8e6fda1033e1c2351def70ad1b75d88faf27ff/libs/scripting/include/atlas/scripting/session.hpp#L39)

Meaningful only for a service failure.

