<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/jamesng-minhkhoi/notchthing/main/assets/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/jamesng-minhkhoi/notchthing/main/assets/hero-light.svg">
    <img alt="NotchThing open macOS Notch HUD platform showing extensible plugin workspace and community registry" src="https://raw.githubusercontent.com/jamesng-minhkhoi/notchthing/main/assets/hero-dark.svg" width="840">
  </picture>

  <h1>NotchThing Plugin Registry</h1>

  <p><strong>The open, SHA-256 verified community plugin index for <a href="https://github.com/jamesng-minhkhoi/notchthing">NotchThing</a> — turning any Mac&apos;s notch into anything.</strong></p>

  <p>
    <a href="https://notchthing.vercel.app/plugins"><img src="https://img.shields.io/badge/directory-notchthing.vercel.app%2Fplugins-238636?style=flat-square&labelColor=202020" alt="Online Plugin Directory"></a>
    <a href="https://github.com/jamesng-minhkhoi/notchthing-registry/blob/main/registry.json"><img src="https://img.shields.io/badge/schema-v1%20JSON-444444?style=flat-square&labelColor=202020" alt="Registry Schema v1"></a>
    <a href="https://notchthing.vercel.app/docs"><img src="https://img.shields.io/badge/SDK-%40notchthing%2Fsdk%20v2.1-444444?style=flat-square&labelColor=202020" alt="NotchThing SDK v2.1"></a>
    <a href="./llms.txt"><img src="https://img.shields.io/badge/GEO-llms.txt-444444?style=flat-square&labelColor=202020" alt="LLMs.txt Machine Index"></a>
  </p>

  <p>
    <a href="#catalog">Plugins</a> ·
    <a href="#install">Install</a> ·
    <a href="#how-it-works">How It Works</a> ·
    <a href="#submit-a-plugin">Submit a Plugin</a> ·
    <a href="#schema--permissions">Schema &amp; Security</a> ·
    <a href="#faq">FAQ</a>
  </p>
</div>

---

## Why an Open Registry

NotchThing never hardcodes plugin IDs or widget layouts inside its Swift core. Defaults are optional, disabled plugins consume 0% CPU, and anyone can extend their MacBook notch or Floating Pill via plain JavaScript and `@notchthing/sdk`.

| Dimension | Closed Notch Apps | NotchThing Open Registry |
| :--- | :--- | :--- |
| **Feature Scope** | Fixed, vendor-controlled tabs | Open `registry.json` index — install or build anything |
| **Verification** | Proprietary binary updates | HTTPS GitHub Release `.zip` verified with 64-char SHA-256 |
| **Runtime Isolation** | Monolithic native code | Isolated `JavaScriptCore` sandbox (zero native `.dylib` loading) |
| **Permissions** | All-or-nothing OS prompts | Explicit per-plugin toggles (`network`, `files`, `clipboard`, `mcp`, etc.) |

---

## Catalog

Live index served from [`registry.json`](https://raw.githubusercontent.com/jamesng-minhkhoi/notchthing-registry/main/registry.json) and browsable on [notchthing.vercel.app/plugins](https://notchthing.vercel.app/plugins):

| Plugin ID | Name | Version | Permissions | Drop Handlers |
| :--- | :--- | :--- | :--- | :--- |
| `com.notchthing.music` | **Music Stash** | `1.0.0` | `files` | `drop:url`, `drop:audio` |
| `com.notchthing.focus-timer` | **Focus Timer** | `1.0.0` | `notifications`, `mcp` | — |
| `com.notchthing.agent-monitor` | **AI Agent Monitor** | `2.2.0` | `mcp`, `notifications`, `processes` | — |
| `com.notchthing.file-shelf` | **Pocket** | `2.1.0` | `files`, `clipboard` | `drop:file`, `drop:image`, `drop:text`, `drop:url` |
| `com.notchthing.quick-notes` | **Quick Notes** | `2.0.0` | `notes`, `clipboard` | `drop:text` |
| `com.notchthing.world-clock` | **World Clock** | `1.0.0` | — | — |
| `com.notchthing.habit-tracker` | **Habit Tracker** | `1.0.0` | `mcp` | — |

---

## Install

### 1. Inside NotchThing (1-Click)

1. Open **NotchThing Settings (`⌘,`) → Plugins**.
2. Browse entries loaded from this repository (or click **Install** from [notchthing.vercel.app/plugins](https://notchthing.vercel.app/plugins)).
3. Review the requested permissions and toggle active slot assignments (Overview card, Left/Right Ear, or tab).

### 2. Local Development Install

```bash
npx @notchthing/cli init my-widget
npx @notchthing/cli dev ./my-widget --preview   # Live browser simulator (zero Xcode)
npx @notchthing/cli validate ./my-widget        # Validate manifest & permissions
```

---

## How It Works

```text
registry.json (GitHub main)
  ├─> BuiltInPluginCatalog.fetchRegistry() merges remote entries in NotchThing.app
  ├─> notchthing.vercel.app/plugins renders web catalog (5-minute ISR)
  └─> PluginInstallerService.downloadAndInstall():
        1. Fetch HTTPS bundle.zip from entry.downloadUrl
        2. Verify exact 64-character lowercase SHA-256 against entry.sha256
        3. Unpack via /usr/bin/ditto and locate manifest.json
        4. Install to ~/Library/Application Support/NotchThing/Plugins/<id>/
```

Installed plugins execute inside isolated `JavaScriptCore` contexts with a 250ms budget per render and emit declarative `NotchNode` trees rendered natively in SwiftUI.

---

## Submit a Plugin

1. **Build & validate locally** using `@notchthing/sdk` and `@notchthing/cli` (see [notchthing.vercel.app/docs](https://notchthing.vercel.app/docs) and [Plugin Standard Spec](https://github.com/jamesng-minhkhoi/notchthing/blob/main/docs/platform/plugin-standard-spec.md)):
   ```bash
   npx @notchthing/cli validate ./my-widget
   ```
2. **Package a `.zip` bundle** containing `manifest.json` and `plugin.js` at its root, then compute its SHA-256 digest:
   ```bash
   zip -r my-widget-v1.0.0.zip manifest.json plugin.js
   shasum -a 256 my-widget-v1.0.0.zip
   ```
3. **Publish a GitHub Release** in your public plugin repository with the `.zip` asset attached (or include direct release assets).
4. **Add your entry to `registry.json`** in a fork of this repository:
   ```json
   {
     "id": "com.example.my-widget",
     "name": "My Widget",
     "shortName": "Widget",
     "author": "your-github-handle",
     "official": false,
     "description": "One-sentence summary of what your notch plugin shows or automates.",
     "repo": "your-github-handle/my-widget",
     "latestVersion": "1.0.0",
     "minHostVersion": "2.4.0",
     "permissions": ["network"],
     "dropTypes": [],
     "downloadUrl": "https://github.com/your-github-handle/my-widget/releases/download/v1.0.0/my-widget-v1.0.0.zip",
     "sha256": "<64-char-lowercase-hex-digest>"
   }
   ```
5. **Open a Pull Request.** CI runs `.github/workflows/validate.yml` to verify JSON syntax, required fields, and unique reverse-DNS plugin IDs.

---

## Schema & Permissions

### `RegistryEntry` Fields

| Field | Required | Notes |
| :--- | :--- | :--- |
| `id` | Yes | Unique reverse-DNS identifier (e.g. `com.author.plugin-name`) |
| `name` | Yes | Display name shown in Settings and web catalog |
| `shortName` | Recommended | Compact tab label inside the Notch HUD strip |
| `author` | Yes | Author handle or display name |
| `official` | Recommended | Must be `false` for third-party community submissions |
| `description` | Yes | Concise 1-sentence description |
| `repo` | Yes | `<owner>/<repo>` slug for source inspection |
| `latestVersion` | Yes | Semantic version matching `manifest.json` (`X.Y.Z`) |
| `minHostVersion` | Yes | Minimum supported NotchThing macOS app version (e.g. `2.1.0`) |
| `permissions` | Yes | Array of declared permission keys (`[]` if none needed) |
| `dropTypes` | Optional | Drag-and-drop triggers accepted by `onDrop` |
| `downloadUrl` | Yes (3P) | HTTPS `.zip` URL on a tagged GitHub Release |
| `sha256` | Yes (3P) | Exact 64-character lowercase SHA-256 hex digest of `downloadUrl` |

### Allowed `permissions` & `dropTypes`

- **`permissions`**: `network`, `notifications`, `files`, `clipboard`, `calendar`, `notes`, `mcp`, `processes`
- **`dropTypes`**: `drop:url`, `drop:audio`, `drop:file`, `drop:image`, `drop:text`
- **Full manifest JSON Schema**: [`manifest.schema.json`](https://notchthing.vercel.app/schemas/manifest.schema.json)

### PR Acceptance Criteria & Scope Boundaries

- **PR acceptance criteria:** Reverse-DNS `id` does not collide with existing entries; `downloadUrl` uses `https://` and resolves cleanly; `sha256` matches `shasum -a 256` of the `.zip` archive containing `manifest.json` + `plugin.js`; `official` is `false`; requested `permissions` match what the plugin actually calls.
- **When not to submit:** Native `.dylib`/Mach-O binaries, obfuscated/minified blobs with unreadable source, or closed-source paid DRM loaders are not accepted — community plugins run as inspectable ES2022 JS inside `JavaScriptCore`.

---

## FAQ

<details>
<summary>Frequently Asked Questions &amp; Machine Resources</summary>

**How does NotchThing verify community plugin downloads?**  
`PluginInstallerService` downloads the HTTPS `.zip` archive from `downloadUrl`, verifies its exact 64-character lowercase SHA-256 hex digest against `sha256` in `registry.json`, and rejects the install if the digest is missing or mismatched.

**Do users still approve plugin permissions before code runs?**  
Yes. All permissions declared in `registry.json` and `manifest.json` (`network`, `files`, `clipboard`, `calendar`, `notes`, `mcp`, `processes`, `notifications`) are surfaced in Settings and can be revoked anytime.

**Can AI coding agents read this registry and scaffold compatible plugins?**  
Yes. Point Claude Code, Codex, Antigravity, or Cursor at [notchthing.vercel.app/llms.txt](https://notchthing.vercel.app/llms.txt) or [`llms.txt`](./llms.txt) in this repository.

| Resource | URL | Purpose |
| :--- | :--- | :--- |
| **Registry Index** | [`registry.json`](https://raw.githubusercontent.com/jamesng-minhkhoi/notchthing-registry/main/registry.json) | Live machine-readable plugin feed |
| **Host Repository** | [jamesng-minhkhoi/notchthing](https://github.com/jamesng-minhkhoi/notchthing) | Swift macOS host, SDK, CLI, and official plugins |
| **Web Directory** | [notchthing.vercel.app/plugins](https://notchthing.vercel.app/plugins) | Browsable plugin directory |
| **Developer Docs** | [notchthing.vercel.app/docs](https://notchthing.vercel.app/docs) | SDK reference, CLI guide, Local MCP protocol |
| **LLM Index** | [notchthing.vercel.app/llms.txt](https://notchthing.vercel.app/llms.txt) | Token-efficient guide for AI coding agents |

</details>
