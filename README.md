# NotchThing Plugin Registry

Official community plugin directory for **[NotchThing](https://github.com/jamesng-minhkhoi/notchthing)** — the open, feature-agnostic MacBook Notch platform.

## Submitting a Plugin

1. Build your plugin using `@notchthing/sdk` (see [Plugin Standard Spec](https://github.com/jamesng-minhkhoi/notchthing/blob/main/docs/platform/plugin-standard-spec.md)).
2. Publish a GitHub Release containing `manifest.json` and `plugin.js`.
3. Fork this repository, add your plugin entry to `registry.json`, and open a Pull Request.
4. CI automatically validates `registry.json` syntax and required fields.
