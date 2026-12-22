# atlas::result_payload

[Library index](library-result)

```cpp
template<class T>
concept atlas::result_payload =  std::is_object_v<T> && std::is_nothrow_move_constructible_v<T> &&
                         std::is_nothrow_destructible_v<T>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/e645b366565e5da2d874fe644269752527de69f0/libs/result/include/atlas/result/result.hpp#L14)

Stored objects can always be transferred and cleaned up without unwinding.

