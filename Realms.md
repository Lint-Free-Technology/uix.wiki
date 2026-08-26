# Realms

The interaction `realm` determines where Broker listens and how its `listen`
value is interpreted.

| Realm | `listen` | Event source | Anchor support |
| --- | --- | --- | --- |
| `browser` | DOM event name, such as `click` or `show-dialog` | Browser `window` during capture | Event-path expressions and `select_tree` |
| `shortcut` | Tinykeys keybinding, such as `"$mod+Shift+K"` | Browser keyboard event | Event-path expressions and `select_tree` |
| `server` | Home Assistant event-bus event name | Active frontend connection | `select_tree` only |

All realms support rules and directives. The selected element is always in the
current browser, so a server event can still update an element or dispatch an
event to it.

## Browser

`browser` listens at `window` during the capture phase. Use it for DOM events
such as `click`, `change`, `show-dialog`, and Home Assistant's custom browser
events.

```yaml
- realm: browser
  listen: show-dialog
  anchor: "&home-assistant $ hui-dialog-create-card"
  directives:
    - type: call
      method: focus
```

The browser event's `detail` object is the root of captured data. See
[Captured-data rules](./rules.md#captured-data-rules) and
[Event directive](./directives.md#event) for how captured data is matched and
reused.

## Shortcut

`shortcut` uses Tinykeys to register a browser keybinding at `window`. Its
`listen` value uses Tinykeys syntax. `$mod` means `Meta` on macOS and `Control`
on Windows and Linux.

```yaml
- realm: shortcut
  listen: "$mod+Shift+K"
  anchor: target
  directives:
    - type: call
      method: focus
```

Keybindings can use a key, a code, modifiers, and sequences. Examples include
`"Escape"`, `"Control+KeyS"`, `"$mod+Shift+K"`, and `"g h"`. Select bindings
that do not conflict with Home Assistant or browser shortcuts.

The initiating `KeyboardEvent` is available to JavaScript actions as `event`.
Its event path can also be used by [interaction anchors](./interaction-anchors.md).

## Server

`server` subscribes to the Home Assistant event bus through the active frontend
connection. It has no browser event target, so its interaction anchor must use
`select_tree`.

```yaml
- realm: server
  listen: state_changed
  anchor: "&home-assistant $$ ha-card"
  rules:
    - type: captured
      path: data.entity_id
      match: light.kitchen
  directives:
    - type: property
      set: uixBrokerUpdated
      value: true
```

For server interactions, captured data has a `data` key containing the Home
Assistant event payload (for example, `data.entity_id` or
`data.new_state.state`).

## Blocking

The `block` directive is available in the browser and shortcut realms. Its
anchor and host-element rules are resolved synchronously; if a `select_tree`
anchor cannot be found immediately, the complete interaction is skipped. This
preserves browser propagation and default-action timing. Server events cannot
be blocked.
