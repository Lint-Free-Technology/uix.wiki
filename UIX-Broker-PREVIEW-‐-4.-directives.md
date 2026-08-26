Directives run one at a time after every interaction rule matches. `block`,
`property`, `event`, `call`, and `action` are supported.

Every directive accepts `wait`, a non-negative number of milliseconds to wait
after it is applied before Broker starts the next directive. A `block` directive
still runs synchronously; its wait delays only later directives.

```yaml
directives:
  - type: event
    name: uix-started
    wait: 250
  - type: action
    action: light.turn_on
```

## Directive anchors

`property`, `event`, and `call` may supply `anchor` to operate on an element
other than the interaction anchor. The path is relative to the interaction
anchor by default. Prefix it with `&` to use an absolute `document`-root
`select_tree` path.

```yaml
directives:
  - type: property
    anchor: "$ ha-dialog"
    set: config.options.title
    value: New title
  - type: event
    anchor: "&home-assistant $$ ha-automation-sidebar"
    name: uix-sidebar-action
```

Omit `anchor` to use the interaction anchor. Use `uix_broker_path($0)` in the
browser console to find a relative path; see
[Interaction Anchors](./interaction-anchors.md#finding-paths-in-the-browser-console).

## Block

`block` calls `preventDefault()` and `stopImmediatePropagation()` on the
initiating browser event.

```yaml
- type: block
```

It is available only in `browser` and `shortcut` realms. Its interaction anchor
and host-element rules must resolve synchronously; if a required `select_tree`
anchor is not already present, Broker skips the complete interaction.

## Property

`property` changes the anchor object. `set` creates any missing plain-object
levels. `clear` removes the final property.

```yaml
- type: property
  set: config.options.title
  value: New title
- type: property
  clear: config.options.icon
```

Values may refer to captured data with `@captured` or `@captured.path`.

```yaml
- type: property
  set: config.entity
  value: "@captured.entity_id"
```

## Event

`event` dispatches a `CustomEvent` on its anchor. `bubbles` and `composed`
default to `false`, matching the DOM API.

```yaml
- type: event
  name: uix-action
  bubbles: true
  composed: true
  data:
    entity: light.example
```

Set `capture_data: true` to broker an event into a modified event. The outgoing
event's `detail` starts with the initiating interaction's captured data; keys in
this directive's `data` then override matching keys. `capture_data` applies
only to the `event` directive.

```yaml
- type: event
  name: uix-action
  capture_data: true
  data:
    source: broker
```

## Call

`call` invokes an anchor method. `method` accepts a safe dot-separated method
path and preserves the method object's `this` binding. `args`, when provided,
must be an array and supports captured-data substitution.

```yaml
- type: call
  method: focus
- type: call
  method: setSelectionRange
  args: [0, 5]
```

## Action

`action` supports Home Assistant service calls, standard frontend actions, and
the UIX-specific actions below.

```yaml
- type: action
  action: light.turn_on
  target:
    entity_id: light.example

- type: action
  action: fire-dom-event
  uix:
    action: toast
    data:
      message: Done

- type: action
  action: javascript
  data:
    code: |
      console.log(anchor, event, captured)
```

The JavaScript action receives `hass`, `anchor`, `event`, and `captured`. Use
JavaScript only from trusted UIX configurations.
