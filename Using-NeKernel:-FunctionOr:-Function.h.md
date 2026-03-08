## Implementation

```cpp
template <typename T, typename... Args>
using FunctionOr = ErrorOr<Function<T, Args...>>;
```

## Brief

An alias of `ErrorOr<Function<T, Args...>>`, which holds a function pointer reference. (`Ref<Function<T, Args...>>`)