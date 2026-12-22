# atlas::diagnostics::emergency_output

[Library index](library-diagnostics)

[Source](https://github.com/ocarizr/atlas-ui/blob/7835cb394208bcf116ec4aa66f5c896ce618cc91/libs/diagnostics/include/atlas/diagnostics/emergency.hpp#L22)

Coordinator-only output. Decline a record by returning false.

## Public Func

<a name="classatlas_1_1diagnostics_1_1emergency__output_1a849bb702a90bb9fc83f4c6f8a4dc5d4a"></a>

### `~emergency_output`

```cpp
virtual atlas::diagnostics::emergency_output::~emergency_output()=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/7835cb394208bcf116ec4aa66f5c896ce618cc91/libs/diagnostics/include/atlas/diagnostics/emergency.hpp#L26)

Release the caller's output independently of the log.

<a name="classatlas_1_1diagnostics_1_1emergency__output_1a4591fc944b92426cea7747e334e8e08e"></a>

### `write`

```cpp
virtual bool atlas::diagnostics::emergency_output::write(memory_failure failure) noexcept=0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/7835cb394208bcf116ec4aa66f5c896ce618cc91/libs/diagnostics/include/atlas/diagnostics/emergency.hpp#L28)

Consume a copy during drain, never on admission.

