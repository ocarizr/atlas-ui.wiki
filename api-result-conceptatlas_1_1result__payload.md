# atlas::result_payload

[Library index](library-result)

```cpp
template<class T>
concept atlas::result_payload =  std::is_object_v<T> && std::is_nothrow_move_constructible_v<T> &&
                         std::is_nothrow_destructible_v<T>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/f851d3ff3b46e6619001b4cf0945ef368be1c99c/libs/result/include/atlas/result/result.hpp#L14)

Stored objects can always be transferred and cleaned up without unwinding.

