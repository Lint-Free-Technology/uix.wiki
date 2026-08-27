UIX Broker turns browser events, keyboard shortcuts, and Home Assistant event-bus
events into declarative interactions. An interaction selects a Browser element, checks
optional rules, then runs directives in their configured order.

```text
Realm → Listen → Interaction anchor → Rules (Optional anchors) → Directives (Optional anchors)
```

Use UIX Broker when an interface behaviour can be configured rather than written
as a custom card, script, or patch. UIX Broker can react to a click, customise an event
before redispatching it, focus an element, update an object property, invoke
a safe element method and even action Javascript with interaction variables available.

```yaml
uix_broker:
  - realm: browser
    listen: click
    anchor: target
    rules:
      - ".action-button"
    directives:
      - type: block
      - type: event
        name: another-action
        data:
          source: action-button
```

## UIX Broker guides

- [Broker](./UIX-Broker-PREVIEW-‐-0.-Broker) — interaction structure, configuration sources, lifecycle, and debugging.
- [Realms](./UIX-Broker-PREVIEW-‐-1.-realms) — browser events, keyboard shortcuts, and Home Assistant event-bus events.
- [Interaction Anchors](./UIX-Broker-PREVIEW-‐-2.-interaction-anchors) — composed event-path and `select_tree` element selection.
- [Rules](./UIX-Broker-PREVIEW-‐-3.-rules) — host-element, captured-data, event, and browser-identity matching.
- [Directives](./UIX-Broker-PREVIEW-‐-4.-directives) — `block`, `property`, `event`, `call`, and Home Assistant actions.

!!! note
    For browser-identity matching [Browser Mod ](https://github.com/thomasloven/hass-browser_mod)is required.
