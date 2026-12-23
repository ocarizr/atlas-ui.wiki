# atlas::streaming::completion_callback

[Library index](library-streaming)

```cpp
template <class... Args>
class atlas::streaming::completion_callback
```

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/streaming/include/atlas/streaming/read_ticket.hpp#L108)

Adapt legacy void consumers and explicit job failures without losing typed outcomes.

## Public Func

<a name="classatlas_1_1streaming_1_1completion__callback_1a07793cc62c2ee2203b8e7e5f248fe9af"></a>

### `completion_callback`

```cpp
atlas::streaming::completion_callback< Args >::completion_callback()=default
```

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/streaming/include/atlas/streaming/read_ticket.hpp#L111)

An empty callback fails admission.

<a name="classatlas_1_1streaming_1_1completion__callback_1ac5a171f4a827cec6ea362e3339ff50b0"></a>

### `completion_callback`

```cpp
template <class Function>
atlas::streaming::completion_callback< Args >::completion_callback(Function function)
requires (!std::same_as<std::decay_t<Function>, completion_callback> && std::invocable<Function&, Args...> && (std::same_as<std::invoke_result_t<Function&, Args...>, void> || (std::same_as<std::invoke_result_t<Function&, Args...>, jobs::job_result> && std::is_nothrow_invocable_v<Function&, Args...>)))
```

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/streaming/include/atlas/streaming/read_ticket.hpp#L120)

Preserve explicit results across type erasure and catalog forwarding.

<a name="classatlas_1_1streaming_1_1completion__callback_1a60dfcfa703205c21daddda99066cd8c9"></a>

### `operator bool`

```cpp
atlas::streaming::completion_callback< Args >::operator bool() const noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/streaming/include/atlas/streaming/read_ticket.hpp#L146)

Check for an empty consumer before reserving bytes.

<a name="classatlas_1_1streaming_1_1completion__callback_1a3b4c56211b82072042eca0a8804f8a22"></a>

### `operator()`

```cpp
jobs::job_result atlas::streaming::completion_callback< Args >::operator()(Args... args) const
```

[Source](https://github.com/ocarizr/atlas-ui/blob/440d44c02b795a45db4387a871ddfe18e99f3def/libs/streaming/include/atlas/streaming/read_ticket.hpp#L152)

Deliver the result exactly once.

