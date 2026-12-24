# atlas::accessibility

[Library index](library-accessibility)

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/accessibility/include/atlas/accessibility/channel.hpp#L15)



- [atlas::accessibility::identity](api-accessibility-structatlas_1_1accessibility_1_1identity)

- [atlas::accessibility::rectangle](api-accessibility-structatlas_1_1accessibility_1_1rectangle)

- [atlas::accessibility::node](api-accessibility-structatlas_1_1accessibility_1_1node)

- [atlas::accessibility::request](api-accessibility-structatlas_1_1accessibility_1_1request)

- [atlas::accessibility::limits](api-accessibility-structatlas_1_1accessibility_1_1limits)

- [atlas::accessibility::snapshot](api-accessibility-classatlas_1_1accessibility_1_1snapshot)

- [atlas::accessibility::channel](api-accessibility-classatlas_1_1accessibility_1_1channel)

## Enum

<a name="channel_8hpp_1aa1a1e3f1e58d4a0f70660bc434f8d10c"></a>

### `role`

```cpp
role
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/accessibility/include/atlas/accessibility/channel.hpp#L26)

Semantic meaning, independent of geometry, painting and physical input.

<a name="channel_8hpp_1aa1a1e3f1e58d4a0f70660bc434f8d10cadb0f6f37ebeb6ea09489124345af2a45"></a>

#### `group`

Meaningful container.

<a name="channel_8hpp_1aa1a1e3f1e58d4a0f70660bc434f8d10ca1cb251ec0d568de6a929b520c4aed8d1"></a>

#### `text`

Readable static content.

<a name="channel_8hpp_1aa1a1e3f1e58d4a0f70660bc434f8d10ca78805a221a988e79ef3f42d7c5bfd418"></a>

#### `image`

Meaningful image; decorative images are omitted.

<a name="channel_8hpp_1aa1a1e3f1e58d4a0f70660bc434f8d10cace50a09343724eb82df11390e2c1de18"></a>

#### `button`

Invokable control.

<a name="channel_8hpp_1aa1a1e3f1e58d4a0f70660bc434f8d10caf1c4a1f939815478af77dfae973dc4cb"></a>

#### `tab_group`

Selection container.

<a name="channel_8hpp_1aa1a1e3f1e58d4a0f70660bc434f8d10cae7f8cbd87d347be881cba92dad128518"></a>

#### `tab`

Selectable tab.

<a name="channel_8hpp_1aa1a1e3f1e58d4a0f70660bc434f8d10ca10ae9fc7d453b0dd525d0edf2ede7961"></a>

#### `list`

Item container.

<a name="channel_8hpp_1aa1a1e3f1e58d4a0f70660bc434f8d10ca172de35339063c0e14aacd028e9ccec4"></a>

#### `list_item`

Selectable item.

<a name="channel_8hpp_1aa1a1e3f1e58d4a0f70660bc434f8d10ca9fced129522f128b2445a41fb0b6ef9f"></a>

#### `checkbox`

Checked-state control.

<a name="channel_8hpp_1aa1a1e3f1e58d4a0f70660bc434f8d10ca10bf08f0bbd6689475be65b4ae441bd9"></a>

#### `slider`

Numeric value control.

<a name="channel_8hpp_1aa1a1e3f1e58d4a0f70660bc434f8d10cae032c7cd01108ae44b508a4089104e0c"></a>

#### `scroll_container`

Scrollable viewport.

<a name="channel_8hpp_1ae005c964745d99b28dea49fbf113e696"></a>

### `action`

```cpp
action
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/accessibility/include/atlas/accessibility/channel.hpp#L78)

Only advertised actions can enter the owner queue.

<a name="channel_8hpp_1ae005c964745d99b28dea49fbf113e696a1818d506396d77b3d035f719885c4cd1"></a>

#### `focus`

Change input focus without activation.

<a name="channel_8hpp_1ae005c964745d99b28dea49fbf113e696a5fb833d20ef9f93596f4117a81523536"></a>

#### `invoke`

Perform the existing semantic activation.

<a name="channel_8hpp_1ae005c964745d99b28dea49fbf113e696a99938282f04071859941e18f16efcf42"></a>

#### `select`

Select a tab/item through its authored action.

<a name="channel_8hpp_1ae005c964745d99b28dea49fbf113e696aabdf882c25e08d9ba219fe33f17591fe"></a>

#### `reveal`

Request existing scroll ensure-visible behavior.

<a name="channel_8hpp_1a9373356eb1f5ff1ee47c24ac75f9b216"></a>

### `channel_error`

```cpp
channel_error
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/accessibility/include/atlas/accessibility/channel.hpp#L102)

Recoverable failures of channel creation, validation and owner operations.

<a name="channel_8hpp_1a9373356eb1f5ff1ee47c24ac75f9b216a2bdb4928901265f0714645f615a5e0fb"></a>

#### `invalid_limits`

A configured budget falls outside the supported interval.

<a name="channel_8hpp_1a9373356eb1f5ff1ee47c24ac75f9b216aa9607257980de2468d8c9c234316ecf4"></a>

#### `wrong_thread`

Only the creating thread may publish, drain or close.

<a name="channel_8hpp_1a9373356eb1f5ff1ee47c24ac75f9b216a349e686330723975502e9ef4f939a5ac"></a>

#### `closed`

Publication attempted after disconnection.

<a name="channel_8hpp_1a9373356eb1f5ff1ee47c24ac75f9b216abb91344eb565430a8ef0e7430b2f1d95"></a>

#### `node_limit`

Too many entries in the publication.

<a name="channel_8hpp_1a9373356eb1f5ff1ee47c24ac75f9b216a08ba7680bdc2af907c05c768e556eeed"></a>

#### `text_limit`

Combined text payload exceeds the byte budget.

<a name="channel_8hpp_1a9373356eb1f5ff1ee47c24ac75f9b216a8aa46f485bd902a62b4277f16a1b4057"></a>

#### `duplicate_identity`

The same identity occurs more than once.

<a name="channel_8hpp_1a9373356eb1f5ff1ee47c24ac75f9b216ad77960ebcd8feb21135cdadd9a5e6383"></a>

#### `invalid_hierarchy`

Invalid identity, role or parent order.

<a name="channel_8hpp_1a9373356eb1f5ff1ee47c24ac75f9b216a431e74d12ab4662241314ccc2649ea5e"></a>

#### `invalid_bounds`

Invalid screen bounds or clipping rectangle.

<a name="channel_8hpp_1a9373356eb1f5ff1ee47c24ac75f9b216a6fd9ef698e6e7d43c6537e23ac089d94"></a>

#### `invalid_range`

Non-finite or inconsistent numeric range.

<a name="channel_8hpp_1a9373356eb1f5ff1ee47c24ac75f9b216afa5c42135790f6b719725ca5edb2f196"></a>

#### `invalid_text`

Malformed UTF-8 or embedded NUL.

<a name="channel_8hpp_1a9373356eb1f5ff1ee47c24ac75f9b216a733b95bece46e103c057b3a3136729e9"></a>

#### `invalid_focus`

Focus is ambiguous, disabled or unsupported.

## Typedef

<a name="channel_8hpp_1a668288b6a57ad9fd9059ecb06433ce4f"></a>

### `channel_result`

```cpp
template <class T>
using atlas::accessibility::channel_result = atlas::result<T, channel_error>
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/accessibility/include/atlas/accessibility/channel.hpp#L118)

Checked outcome of a semantic operation.

## Func

<a name="channel_8hpp_1a5b0191a9b6898d59a39b1164b1b45575"></a>

### `validate`

```cpp
channel_result< void > atlas::accessibility::validate(std::span< const node > nodes, limits bounds)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/accessibility/include/atlas/accessibility/channel.hpp#L158)

Check hierarchy, numeric data, text and focus against the supplied budgets.

<a name="channel_8hpp_1ad0e738c54c360e81634942986ccfa9d9"></a>

### `supports`

```cpp
bool atlas::accessibility::supports(const node &source, action operation) noexcept
```

[Source](https://github.com/ocarizr/atlas-ui/blob/0ab1cde4c1a93bdbde05feca5c64d8f8eed12196/libs/accessibility/include/atlas/accessibility/channel.hpp#L159)

State-aware capability check.

