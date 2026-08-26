An interaction anchor selects the element that host-element rules inspect and
directives use by default. Browser and shortcut interactions can select from
the initiating event's composed path or use a UIX `select_tree` path. Server
interactions use `select_tree` only.

## Event-path anchors

Event-path expressions are evaluated right to left from the implicit `target`,
the innermost element in `event.composedPath()`.

| Anchor | Result |
| --- | --- |
| `target` | The original innermost event target. |
| `< [target]` | The parent element of `target`. `target` is optional. |
| `<$ [target]` | The first shadow host above `target`. `target` is optional. |
| `<selector> <$ [target]` | The first matching element in the light DOM of that first shadow host. |
| `<selector> <$$ [target]` | The first matching element while walking outward through the composed path and crossing shadow roots. |

```yaml
# Nearest shadow host of the event target
anchor: "<$"

# A matching element in that host's light DOM
anchor: "ha-automation-row <$"

# The first matching element anywhere in the outward composed path
anchor: "ha-automation-row <$$"
```

`<` and `<$` accept `target` explicitly, but it is normally clearer and more
compact to omit it. `<$$` requires a selector.

## Select-tree anchors

Use a normal UIX `select_tree` path when an anchor is not determined by the
event path, including every server interaction. The compact `&` form starts
from `document`; the long form uses `select_tree`.

```yaml
# Compact absolute form
anchor: "&home-assistant $ hui-dialog-create-card"

# Long form
anchor:
  select_tree: "home-assistant $ home-assistant-main $ ha-panel-lovelace $ hui-root"
```

For non-`block` interactions, Broker retries a missing `select_tree` anchor for
up to two seconds. This is useful for interfaces, such as dialogs, that mount
after their initiating event fires.

## Finding paths in the browser console

Select an element in the browser inspector and run:

```javascript
uix_broker_absolute_path($0)
```

This reports a compact absolute interaction-anchor path beginning with `&`.

For a directive or rule anchor relative to a previously resolved interaction
anchor, use:

```javascript
uix_broker_path($0)
```

It chooses the closest matching recent interaction anchor. Pass the anchor
explicitly as a second argument when multiple interactions overlap:

```javascript
uix_broker_path($0, $1)
```

See [DOM inspection helpers](../concepts/dom.md#uix_broker_path0-broker-directive-anchor-helper)
for the console helper details.
