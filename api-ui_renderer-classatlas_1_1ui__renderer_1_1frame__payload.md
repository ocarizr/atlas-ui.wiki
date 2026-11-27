# atlas::ui_renderer::frame_payload

[Library index](library-ui_renderer)

[Source](https://github.com/ocarizr/atlas-ui/blob/097bdf08a9d9c14dd654699d4a710763f276b5e6/libs/ui_renderer/include/atlas/ui_renderer/paint_renderer.hpp#L12)

Both handoff threads may safely destroy this packet.

## Public Attrib

<a name="classatlas_1_1ui__renderer_1_1frame__payload_1abe787e9324dab7c822fb54ed6ba9a26a"></a>

### `paint`

```cpp
const ui::paint_snapshot atlas::ui_renderer::frame_payload::paint
```

[Source](https://github.com/ocarizr/atlas-ui/blob/097bdf08a9d9c14dd654699d4a710763f276b5e6/libs/ui_renderer/include/atlas/ui_renderer/paint_renderer.hpp#L19)

Owns no thread-affine graphics objects.

## Public Func

<a name="classatlas_1_1ui__renderer_1_1frame__payload_1a576ad3a23cc9f1469710d38d4a775b6d"></a>

### `frame_payload`

```cpp
atlas::ui_renderer::frame_payload::frame_payload(ui::paint_snapshot value)
```

[Source](https://github.com/ocarizr/atlas-ui/blob/097bdf08a9d9c14dd654699d4a710763f276b5e6/libs/ui_renderer/include/atlas/ui_renderer/paint_renderer.hpp#L15)

Retain immutable CPU geometry across the main/render handoff.

