## UIX Broker is in PREVIEW and this documentation subject to change.

An interaction has a `realm`, a `listen` value, an interaction `anchor`, optional
`rules`, and an ordered list of `directives`.

```yaml
uix_broker:
  - realm: browser
    listen: click
    anchor: target
    rules:
      - ".action-button"
    directives:
      - type: property
        set: config.active
        value: true
      - type: event
        name: uix-action
        bubbles: true
        composed: true
```

See [Realms](./UIX-Broker-PREVIEW-‐-1.-realms), [Interaction Anchors](./UIX-Broker-PREVIEW-‐-2.-anchors),
[Rules](./UIX-Broker-PREVIEW-‐-3.-rules), and [Directives](./UIX-Broker-PREVIEW-‐-4.-directives) for each part of an
interaction.

## Interaction options

| Key | Description |
| --- | --- |
| `realm` | Where UIX listens: `browser`, `shortcut`, or `server`. |
| `listen` | The DOM event name, Tinykeys binding, or Home Assistant event-bus event name for the selected realm. |
| `anchor` | The element to inspect and use as the default directive target. |
| `rules` | Optional conditions that must all match before directives run. |
| `directives` | Ordered actions to apply when the interaction matches. |
| `enabled` | Defaults to `true`. Set to `false` to retain an interaction in configuration without registering it. |
| `reentrant` | Defaults to `true`. Set to `false` to ignore matching events while the interaction is resolving or running. |
| `debug` | Set to `true` to log the interaction lifecycle in the browser developer console. |

Each interaction is independent. All of its rules must match before directives
run, and directives run one at a time in configuration order.

`reentrant: false` is useful when an interaction dispatches the same event that
started it. The interaction is considered active while anchors are resolving,
directives are running, and directive waits are in progress.

## Configuration sources

Configure interactions in the UIX options flow, in one or more registered YAML
files, or both. Open **Settings → Devices & services → UIX → Configure →
Configure Broker** for the UI configuration and file-management actions.

Each YAML file is a mapping with a top-level `uix_broker` list:

```yaml
uix_broker:
  - realm: browser
    listen: click
    anchor: target
    directives:
      - type: block
```

Use **Manage Broker files** to register, deregister, or reload files. File paths
may be absolute or relative to the Home Assistant configuration directory.
Registered files are read in registration order, then UI-configured interactions
are appended. All interactions are delivered to connected browsers as one list.

YAML file configurations use the same Home Assistant YAML resolution as
Foundries, including `!include` and `!secret`. The **UIX Broker** action in
**Developer Tools → YAML** reloads all registered Broker files and reports file
errors. For YAML-mode dashboards, the dashboard's built-in **Refresh** action
also reloads registered Broker files.

## Execution order

Broker evaluates captured-data, event, and browser-identity rules before it
resolves the interaction anchor. Host-element rules are evaluated after the
anchor is available. This lets a captured-data rule reject an interaction before
an expensive `select_tree` lookup.

For a non-`block` interaction, `select_tree` anchors are retried every 50 ms for
up to two seconds. This permits an event such as `show-dialog` to select an
element that is still mounting, without delaying interactions whose anchors
already exist.

## Debugging

Set `debug: true` on an interaction to log listener activity, anchor resolution,
every rule result, and each directive before and after it runs. Messages are
labelled with the interaction's realm and listen value.

```yaml
- realm: browser
  listen: click
  anchor: target
  debug: true
  rules:
    - ".action-button"
  directives:
    - type: event
      name: uix-action
```

