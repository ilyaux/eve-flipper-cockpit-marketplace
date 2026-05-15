# Eve Flipper Cockpit Marketplace

Community and official JSON workspace layouts for Eve Flipper.

The app reads `marketplace.json` as a public catalog. Each entry points to a JSON layout file under `layouts/`.

## Structure

- `marketplace.json` - public catalog consumed by Eve Flipper.
- `layouts/` - installable cockpit workspace layouts.
- `ideas/` - community ideas before they are promoted into installable layouts.
- `schemas/cockpit-marketplace.schema.json` - catalog validation schema.

## Rules

- Do not store ESI tokens, session cookies, wallet history, orders, assets or private database data.
- Layouts may include UI settings, filter presets, scan parameters and theme metadata.
- Keep each layout focused on one workflow.

## Adding a layout

1. Add a JSON file to `layouts/`.
2. Add a matching entry to `marketplace.json`.
3. Keep `verified` false for community submissions until reviewed.
