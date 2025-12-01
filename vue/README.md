# vuci-components-task

A tiny Vuci app that lets you manage UCI **interface** sections in a simple UI.

## What it does
- Lists interfaces (name, address, netmask) with **Edit** and **Delete**.
- **Create Interface** panel below the table (validates name & uniqueness).
- **Edit** modal:
  - Switch protocol (**static/dhcp**).
  - Shows static fields (address/netmask/gateway) when needed.
  - DNS as a multi-value list.

```

## Notes
- When switching to **dhcp**, static fields are cleared automatically.
- If UI doesn’t refresh after changes, the page reload or re-open modal will reflect updates.
