# atlas::input::modifier_chain

[Library index](library-input)

[Source](https://github.com/ocarizr/atlas-ui/blob/78f376db5e30eb15215b9666e39a8d1cb600a8a7/libs/input/include/atlas/input/processors.hpp#L57)

Ordered bounded immutable modifier composition.

- [atlas::input::value_modifier](api-input-classatlas_1_1input_1_1value__modifier)

## Public Func

<a name="classatlas_1_1input_1_1modifier__chain_1a48e9908ce49fefebb42cf06078a490ab"></a>

### `modifier_chain`

```cpp
atlas::input::modifier_chain::modifier_chain(std::vector< std::shared_ptr< const value_modifier > > modifiers)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/78f376db5e30eb15215b9666e39a8d1cb600a8a7/libs/input/include/atlas/input/processors.hpp#L61)

Retain at most eight nonnull immutable modifiers.

Retain at most eight nonnull processors, applied in authored order.

<a name="classatlas_1_1input_1_1modifier__chain_1a4ac8fc750e9dd4b2af4772c584c55c92"></a>

### `apply`

```cpp
input_value atlas::input::modifier_chain::apply(input_value value) const override
```

[Source](https://github.com/ocarizr/atlas-ui/blob/78f376db5e30eb15215b9666e39a8d1cb600a8a7/libs/input/include/atlas/input/processors.hpp#L64)

Sequential lightweight transformations.

