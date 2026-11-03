# atlas::ui::invalidation

[Library index](library-ui)

[Source](https://github.com/ocarizr/atlas-ui/blob/1f8d38323eb599afb237f18e69b43eceb04e14d6/libs/ui/include/atlas/ui/element_state.hpp#L21)

Conservative pending work flags; acknowledgment is explicit and owner-only.

## Public Attrib

<a name="structatlas_1_1ui_1_1invalidation_1a79f9c2a6b42449cff77da4046aa437ba"></a>

### `layout`

```cpp
bool atlas::ui::invalidation::layout = true
```

[Source](https://github.com/ocarizr/atlas-ui/blob/1f8d38323eb599afb237f18e69b43eceb04e14d6/libs/ui/include/atlas/ui/element_state.hpp#L23)

Geometry-affecting state or hierarchy has changed.

<a name="structatlas_1_1ui_1_1invalidation_1a38e83c15b58f3835847ff880ba823e94"></a>

### `paint`

```cpp
bool atlas::ui::invalidation::paint = true
```

[Source](https://github.com/ocarizr/atlas-ui/blob/1f8d38323eb599afb237f18e69b43eceb04e14d6/libs/ui/include/atlas/ui/element_state.hpp#L24)

Visual state or hierarchy has changed.

