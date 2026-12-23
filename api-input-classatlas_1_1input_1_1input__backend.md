# atlas::input::input_backend

[Library index](library-input)

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/input/include/atlas/input/events.hpp#L104)

Startup/shutdown and SDK ownership belong to the concrete adapter/composition root.

## Public Func

<a name="classatlas_1_1input_1_1input__backend_1a3da8376c4b28bf973bc519438d377138"></a>

### `~input_backend`

```cpp
virtual atlas::input::input_backend::~input_backend()=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/input/include/atlas/input/events.hpp#L107)

Stop native callbacks before releasing dependencies.

<a name="classatlas_1_1input_1_1input__backend_1a9b09463c05d255dca92562df17e02b41"></a>

### `pump`

```cpp
virtual void atlas::input::input_backend::pump(event_queue &destination)=0
```

[Source](https://github.com/ocarizr/atlas-ui/blob/aca1b5f574197b2fb43279e005b9ce14d2e00c93/libs/input/include/atlas/input/events.hpp#L109)

Collect currently ready events on the owner; never wait or dispatch client callbacks.

Enqueue ready data on the owner, never wait for the next hardware sample.

