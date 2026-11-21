# atlas::scripting::condition_evaluation

[Library index](library-scripting)

[Source](https://github.com/ocarizr/atlas-ui/blob/dc3ebe9c7f1161c6782a7b282bb5e1c80e04f6ae/libs/scripting/include/atlas/scripting/callables.hpp#L141)

Owned result independent of the temporary Lua stack or native invocation.

## Public Attrib

<a name="structatlas_1_1scripting_1_1condition__evaluation_1a166af21269c004fbfc596c37e9c7f546"></a>

### `status`

```cpp
condition_status atlas::scripting::condition_evaluation::status =
condition_status::invalid
```

[Source](https://github.com/ocarizr/atlas-ui/blob/dc3ebe9c7f1161c6782a7b282bb5e1c80e04f6ae/libs/scripting/include/atlas/scripting/callables.hpp#L143)

Fail closed until successfully evaluated.

<a name="structatlas_1_1scripting_1_1condition__evaluation_1ade1e3a765a3caef01ca44430a0c1dab5"></a>

### `diagnostic`

```cpp
std::string atlas::scripting::condition_evaluation::diagnostic {}
```

[Source](https://github.com/ocarizr/atlas-ui/blob/dc3ebe9c7f1161c6782a7b282bb5e1c80e04f6ae/libs/scripting/include/atlas/scripting/callables.hpp#L145)

Owned failure description, empty for ordinary true/false.

## Public Func

<a name="structatlas_1_1scripting_1_1condition__evaluation_1a0e3cd20da4d309fbff99c0d07fe40ee2"></a>

### `allowed`

```cpp
bool atlas::scripting::condition_evaluation::allowed() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/dc3ebe9c7f1161c6782a7b282bb5e1c80e04f6ae/libs/scripting/include/atlas/scripting/callables.hpp#L147)

Successful permission only.

