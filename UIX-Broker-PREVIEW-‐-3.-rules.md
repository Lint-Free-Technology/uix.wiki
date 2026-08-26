Every interaction rule must match before Broker runs its directives. Rules that
need only event data are evaluated before the interaction anchor is resolved;
host-element rules are evaluated after it is available.

## Host-element rules

String rules use UIX host-element path matching. Tag, class, id, attribute, and
property selectors are supported.

```yaml
rules:
  - "hui-button.action-button[data-action]"
  - "{.config.entity=light.example}"
  - "{.controller=undefined}"
  - "{!.uixBrokerGuard}"
```

`{.property=undefined}` matches only when the property exists and its value is
`undefined`. `{!.property}` matches only when the property is absent.

By default a host-element rule is evaluated against the interaction anchor. Use
the expanded form to inspect a different element. A rule anchor is relative to
the interaction anchor; prefix it with `&` to select from `document`.

```yaml
rules:
  - match: ha-automation-row
  - anchor: "&home-assistant $$ ha-automation-sidebar"
    match: "{._yamlMode=false}"
```

Rule anchors use the same [select-tree syntax](./interaction-anchors.md#select-tree-anchors)
as directive anchors and are retried while a non-`block` interaction is running.

## Typed rules

Typed rules have a `type` key. The supported types are `browserid`, `event`,
and `captured`.

### Browser identity

The `browserid` rule matches UIX's browser identity. Use `id`, `browser_id`, or
`value` for the expected identity.

```yaml
rules:
  - type: browserid
    id: kitchen-tablet
```

### Event name

The `event` rule asserts an event name. It is particularly useful for server
interactions.

```yaml
rules:
  - type: event
    name: state_changed
```

## Captured-data rules

Use `type: captured` to match data collected from the initiating event. `path`
is a dot-separated optional-chaining path relative to captured data; do not
start it with `@captured`.

For browser and shortcut interactions, captured data starts at the DOM event's
`detail`. For server interactions, Home Assistant event data is under `data`.
Array indexes are supported.

```yaml
rules:
  - type: captured
    path: data.new_state.state
    match:
      operator: ">="
      value: 20
```

Simple match values support exact values, wildcards, regular expressions, and
numeric comparisons:

```yaml
rules:
  - type: captured
    path: button
    match: "save*"
  - type: captured
    path: room
    match: "/^kitchen/i"
  - type: captured
    path: count
    match: ">= 20"
```

### Advanced matching

A matcher object supports `operator`, `value` (or `match`), `ignore_case`,
`exists`, and nested `and`, `or`, and `not` compositions.

Supported operators are `>`, `<`, `=`, `<=`, `>=`, `==`, `!=`, `contains`,
`starts_with`, `ends_with`, and `is_undefined`.

```yaml
rules:
  - type: captured
    path: button
    match:
      or:
        - "save*"
        - "/^submit$/i"
  - type: captured
    path: count
    match:
      and:
        - "> 0"
        - "<= 10"
  - type: captured
    path: data.value
    match:
      operator: is_undefined
      exists: true
```

`is_undefined` with `exists: true` distinguishes a present property whose value
is `undefined` from a missing path. Use `exists: false` to explicitly match a
missing path.

### Compact captured-data form

For compact configurations, map one or more captured paths directly in an
object rule. Every entry must match. The `@captured` prefix is retained only in
this compact form.

```yaml
rules:
  - "@captured.user.role": admin
    "@captured.enabled": true
```
