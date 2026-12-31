<p align="center">
  <img src="extension/icons/128.png" alt="CSI icon" width="96">
</p>

# CSI

**English** | [简体中文](README.md)

CSI lets a coding agent use your regular Chrome session. It can open a dedicated tab group, enter a search query, check the results and capture a screenshot. You can follow the steps in the same browser.

**[Installation guide](https://ximing.github.io/csi/#quickstart)** · [Chrome extension](https://chromewebstore.google.com/detail/csi/mlnlngdpkodcnblmdgdnlaidijaffeol) · [Local daemon](https://github.com/ximing/csi/releases/latest) · [Project overview](https://ximing.ren/works/csi/)

After connecting the extension and daemon, try giving your agent this task on a public demo page.

> Open the [RabJS examples](https://ximing.github.io/rab/#/guides/demos), read the counter, click “+1” once, check that the value increased by one and take a screenshot.

## Architecture

```
AI client (Claude Code skill)
        │  HTTP POST /command  (JSON)
        ▼
┌─────────────────────────────┐
│  daemon (Go)                │  127.0.0.1:10088
│  HTTP server + WS server    │  loopback default, optional auth
└─────────────────────────────┘
        ▲  WebSocket /ws  (extension is the WS client, auto-reconnects)
        │
┌─────────────────────────────┐
│  Chrome extension (MV3 SW)  │  runs in your real Chrome
│  executes tools via CDP     │  debugger API on your tabs
└─────────────────────────────┘
```

- The daemon is an HTTP server for AI clients and a WebSocket server for the extension. The extension connects out to the daemon; only one extension connection is kept at a time.
- Every command carries a `session` name; each session's tabs are collected into a Chrome tab group (`agent:<session>`) so you can see at a glance what the agent is doing.
- Screenshots and PDFs are written to disk by the daemon and returned as file paths.

The full wire contract is in [docs/protocol.md](docs/protocol.md).

## Quick start

Prerequisites: Chrome. The extension comes from the [Chrome Web Store](https://chromewebstore.google.com/detail/csi/mlnlngdpkodcnblmdgdnlaidijaffeol) or a prebuilt zip on [GitHub Releases](https://github.com/ximing/csi/releases). The daemon is always a prebuilt binary from Releases — no Go/Node, and you do not need to build from source.

### Option A — Chrome Web Store (recommended)

**1. Install the extension** from the [Chrome Web Store](https://chromewebstore.google.com/detail/csi/mlnlngdpkodcnblmdgdnlaidijaffeol).

**2. Install the daemon** (and Claude Code skills). `--no-extension` skips the unpacked zip — the store already has the extension:

```bash
# macOS / Linux
curl -fsSL https://raw.githubusercontent.com/ximing/csi/master/scripts/install.sh | bash -s -- --no-extension
```

```powershell
# Windows (PowerShell 5.1+)
$env:CSI_NO_EXTENSION='1'; irm https://raw.githubusercontent.com/ximing/csi/master/scripts/install.ps1 | iex
```

**3. Open the extension popup** and confirm it shows "connected".

**4. Check everything is wired up** (the installer already started the daemon; `csi start` is idempotent — safe to run anytime):

```bash
curl -s http://127.0.0.1:10088/status
# → {"running":true,"extension_connected":true,...}
```

### Option B — GitHub Release (sideload)

Use this when you cannot use the Chrome Web Store. The installer downloads the prebuilt daemon, `csi-extension.zip`, and skills.

**1. Install** — daemon → `~/.csi/bin`, extension → `~/.csi/extension`, Claude Code skills → `~/.claude/skills/csi` + `~/.claude/skills/csi-e2e`; the daemon is started at the end:

```bash
# macOS / Linux
curl -fsSL https://raw.githubusercontent.com/ximing/csi/master/scripts/install.sh | bash
```

```powershell
# Windows (PowerShell 5.1+)
irm https://raw.githubusercontent.com/ximing/csi/master/scripts/install.ps1 | iex
```

**2. Load the extension in Chrome** (manual step): `chrome://extensions` → Developer mode → Load unpacked → select `~/.csi/extension`. Open the extension popup and confirm it shows "connected".

**3. Check status** — same `curl` as in Option A.

Both installers accept the same flags: `--no-extension` / `-NoExtension` (skip the unpacked zip; also `CSI_NO_EXTENSION=1`), `--no-start` / `-NoStart` (don't start the daemon), `--no-autostart` / `-NoAutostart` (don't register login autostart; also `CSI_NO_AUTOSTART=1`; re-running the installer turns autostart back on even after `csi autostart off`), `--no-skill` / `-NoSkill` (skip skills entirely), `--agents codex,cursor` / `-Agents codex,cursor` (pick skill targets — see [Coding Agent Skills](#coding-agent-skills)), `-y` / `-Yes` (don't prompt before overwriting an existing skill install). Pin a specific release with `CSI_VERSION=v0.1.0`.

### Option C — Homebrew (macOS / Linux, daemon only)

If you live in Homebrew, the daemon is available from our tap — prebuilt binary, managed by `brew services` with KeepAlive (restarts on crash, starts at login):

```bash
brew tap ximing/csi
brew install csi
brew services start csi
```

Notes:

- The formula installs **only the daemon**. Get the extension from the Chrome Web Store (Option A, steps 1 & 3), and the skills via your agent's plugin command (see [Coding Agent Skills](#coding-agent-skills)).
- Stop / restart with `brew services stop|restart csi` — a plain `csi stop` won't stick: KeepAlive brings the daemon right back.
- Already running a curl-installed daemon? Stop it first (`csi stop`, or `~/.csi/bin/csi stop`) so the two don't fight over port `10088`.

| | curl installer (Options A/B) | Homebrew (Option C) |
|---|---|---|
| Installs | daemon + skills (+ extension zip) | daemon only |
| Binary | `~/.csi/bin/csi` | Homebrew prefix |
| Start / stop | `csi start` / `csi stop` | `brew services start|stop csi` |
| Login persistence | `csi autostart` (no KeepAlive) | `brew services` KeepAlive |

**Drive the browser:**

```bash
curl -s -X POST http://127.0.0.1:10088/command \
  -H 'Content-Type: application/json' \
  -d '{"action":"navigate","args":{"url":"https://example.com","newTab":true,"group_title":"Demo"},"session":"demo"}'

curl -s -X POST http://127.0.0.1:10088/command \
  -H 'Content-Type: application/json' \
  -d '{"action":"snapshot","args":{},"session":"demo"}'

curl -s -X POST http://127.0.0.1:10088/command \
  -H 'Content-Type: application/json' \
  -d '{"action":"screenshot","args":{},"session":"demo"}'
```

The installer also copies two Claude Code skills to `~/.claude/skills/`: `csi` (browser control — used automatically whenever you ask Claude Code to interact with websites) and `csi-e2e` (e2e test suites — see below).

## Upgrading

Pick the channel that matches how you installed:

- **Re-run the installer** — it is idempotent, so the install commands from [Quick start](#quick-start) double as a full upgrade (daemon + skills + extension zip). The daemon is restarted automatically at the end.
- **`csi update`** — updates just the daemon binary in place: downloads the new release, verifies the checksum, swaps the binary, and restarts the daemon if it is running. `csi update --check` only reports versions (`current` / `latest` / `update_available`) without changing anything; `--with-skills` also refreshes the skill packs under `~/.claude/skills/`, `--with-extension` refreshes the sideloaded extension under `~/.csi/extension`. Homebrew installs are refused (self-update would overwrite brew-managed files) — use `brew upgrade csi` instead.
- **`brew upgrade csi`** — for Homebrew (Option C) users.

The installer also registers a **daily update task** alongside login autostart: once a day it probes for a new release and self-updates the daemon. `csi autostart off` removes both the login entry and the daily task; `csi autostart on` brings both back. To see what it would find, run `csi update --check` yourself.

The extension and the skills move on their own tracks:

- **Chrome Web Store extension** — Chrome updates it automatically; nothing to do.
- **Sideloaded extension** — re-run the installer or `csi update --with-extension`, then hit reload on `chrome://extensions`.
- **Skills** — `csi update --with-skills`, re-run the installer, or re-install via your agent's plugin command.

## Uninstalling

```bash
csi uninstall        # asks for confirmation; -y skips the prompt
```

This stops the daemon, removes login autostart and the daily update task, and deletes `~/.csi` (binary, config, logs). Two things it deliberately leaves to you:

- **Skill directories** — remove `~/.claude/skills/csi` and `~/.claude/skills/csi-e2e` (plus the copies under any other agents' skill dirs you installed to).
- **Chrome extension** — remove it at `chrome://extensions`. For a sideloaded install the unpacked entry is enough; `~/.csi/extension` is already gone.

Homebrew installs keep the binary in the brew prefix, so finish with `brew services stop csi && brew uninstall csi`.

## MCP server

`csi mcp` runs a stdio MCP server exposing all 21 browser tools. It is a thin proxy: each tool call is forwarded to the local daemon's `POST /command` (same `CSI_PORT`, default 10088), so the daemon must be running (`csi start`).

Mount it in Claude Code:

```bash
claude mcp add csi -- ~/.csi/bin/csi mcp
```

Each tool also takes an optional top-level `session` argument (default `"default"`) that maps to the daemon's session field. `screenshot`/`save_as_pdf` return a file path — view it with the Read tool.

## E2E testing skill

The installer also drops a second skill, `csi-e2e`, into `~/.claude/skills/`. It turns natural-language browser scenarios into replayable e2e regression suites — driven by the same daemon, no test framework, no dependencies beyond Node ≥ 18:

1. **Describe** — the model writes `e2e/cases/<name>.md` in your project: a header declaring the URL under test and how to start the app, then numbered steps each with a machine-checkable 【预期】.
2. **Verify** — it executes the case live in your real Chrome via the daemon, iterating until every expectation holds.
3. **Solidify** — what passed gets translated into `e2e/suites/<name>.mjs` (plain Node scripts talking to the daemon over HTTP).
4. **Replay** — `node e2e/run.mjs [suite...]`, no model involved.

Ask Claude Code to "write an e2e test for X" in any web project and the skill kicks in. See [skills/csi-e2e/SKILL.md](skills/csi-e2e/SKILL.md) for the full workflow.

## Coding Agent Skills

CSI ships [Agent Skills](https://code.claude.com/docs/en/claude-code/skills) in [`skills/`](./skills) that teach coding agents to drive your real Chrome browser:

| Skill | Purpose |
| --- | --- |
| [`csi`](./skills/csi) | Drive the user's real Chrome via the local daemon — navigate, click, type, screenshot, save PDF, with real login sessions. |
| [`csi-e2e`](./skills/csi-e2e) | Turn natural-language browser scenarios into replayable e2e regression suites (describe → verify → solidify → replay). |

The skills are plain `SKILL.md` documents (plus `references/` and templates) with no runtime dependency, so the same files work across coding tools. Installation differs by tool — if you use more than one, install separately for each.

### Claude Code

```bash
/plugin marketplace add ximing/csi
/plugin install csi@csi
```

Or manually: `cp -r skills/csi skills/csi-e2e ~/.claude/skills/`

### Codex App / Codex CLI

This repository doubles as a Codex plugin marketplace (see [`.agents/plugins/marketplace.json`](.agents/plugins/marketplace.json)), so no official listing is needed:

```bash
codex plugin marketplace add ximing/csi
codex plugin add csi@csi
```

### Cursor

The plugin manifest lives at [`.cursor-plugin/plugin.json`](.cursor-plugin/plugin.json). In Cursor Agent chat run `/add-plugin csi`, or search for `csi` in the plugin marketplace. Manually, copy the skill directories into `.cursor/skills/` of your project.

### Grok Build CLI

Install from xAI's official plugin marketplace (listing in review at [xai-org/plugin-marketplace#266](https://github.com/xai-org/plugin-marketplace/pull/266)):

```bash
grok plugin install csi@xai-official --trust
```

### Kimi Code

```text
/plugins install https://github.com/ximing/csi
```

Then start a fresh session (`/new`) so the plugin loads.

### OpenCode

Add the plugin to `opencode.json` (global or project-level); it registers `skills/` through OpenCode's plugin system:

```json
{
  "plugin": ["csi@git+https://github.com/ximing/csi.git"]
}
```

### Pi

```bash
pi install git:github.com/ximing/csi
```

The package manifest in [`package.json`](package.json) declares the `skills/` directory for Pi's native skill discovery.

> Note: the shell/PowerShell installers in [Quick start](#quick-start) can also drop the skills into other tools' directories directly — run them with `--agents codex,cursor,agents,opencode` (or `all`; PowerShell: `-Agents ...`). Default is `claude` only. Targets: `~/.codex/skills/` (Codex), `~/.cursor/skills/` (Cursor), `~/.agents/skills/` (the cross-tool standard dir, read by Cursor and OpenCode), `~/.config/opencode/skills/` (OpenCode). Kimi, Grok Build, and Pi use their own plugin install commands above — the installer doesn't cover them. The daemon is still required either way; the Chrome extension comes from the [Chrome Web Store](https://chromewebstore.google.com/detail/csi/mlnlngdpkodcnblmdgdnlaidijaffeol) or the Release zip. Skills only teach the agent how to talk to the daemon.

## Tools

21 tools: `navigate`, `find_tab`, `snapshot` (default compact YAML accessibility tree with `@e` refs), `click`, `fill` (inputs + contenteditable), `evaluate`, `network`, `mouse_click` (trusted coordinate-level clicks), `wait`, `scroll`, `hover`, `key_type`, `send_keys`, `cdp` (raw passthrough), `screenshot`, `save_as_pdf`, `upload`, `list_tabs`, `close_tab`, `close_session`, `list_frames`. See [docs/protocol.md](docs/protocol.md) §4 for the exact contract.

## Directory layout

```
csi/
├── docs/protocol.md        # the single source of truth for the wire protocol
├── daemon/                 # Go daemon (HTTP + WS server, session state)
│   └── cmd/csi/
├── extension/              # Chrome MV3 extension (TypeScript, service worker)
│   └── dist/               # build output — load this in chrome://extensions
├── skills/csi/             # coding-agent skill: browser control (SKILL.md + references/)
├── skills/csi-e2e/         # coding-agent skill: describe→verify→solidify→replay e2e suites
├── .claude-plugin/         # plugin manifests: Claude Code, Codex, Cursor, Kimi, OpenCode, Pi
│   └── ...                 # (.claude-plugin/ .codex-plugin/ .agents/ .cursor-plugin/ .kimi-plugin/ .opencode/)
├── scripts/                # installers: install.sh (macOS/Linux), install.ps1 (Windows)
└── .github/workflows/      # release.yml — tag v* → cross-build daemon + extension → GitHub Release
```

## Development

This section is for contributors. To *use* CSI, install the extension from the Chrome Web Store or a GitHub Release zip — do not build from source unless you are changing the code.

```bash
# daemon
cd daemon
go test ./...
go build -o ~/.csi/bin/csi ./cmd/csi

# extension
cd extension
npm install
npm run build        # outputs extension/dist — reload in chrome://extensions

# release (pushes a tag → workflow cross-builds everything and drafts a Release)
git tag v0.1.0 && git push origin v0.1.0
```

Protocol changes: edit `docs/protocol.md` first, then update both sides. The protocol file is the contract; implementations must follow it.

Port: default `10088`, override with the `CSI_PORT` environment variable (set the same port in the extension popup). Click the extension icon → Settings to open the options page: view daemon status, change the port / log retention days / tool timeout, and adjust the auto-reconnect interval.

## Security notes

- The daemon defaults to `127.0.0.1` with authentication disabled. `bind_host` / `CSI_HOST` can change the bind address. Authentication is active when `auth_enabled` is true and `api_key` is nonempty: HTTP APIs use `Authorization: Bearer <key>`, and `/ws` uses `?api_key=<key>`. `/healthz`, `/admin`, and the root path are exempt. See protocol §2.7.
- With the default settings, local processes that can reach the loopback port can drive the browser. A non-loopback bind expands access; enabling authentication requires callers to hold the key. The WebSocket Origin check is separate from authentication.
- `evaluate` and `cdp` are arbitrary code execution channels in the page. That is a designed capability, not a bug — treat skill prompts accordingly.
- `screenshot` / `save_as_pdf` write the caller-supplied `path` as-is (parents created, existing files overwritten). There is no path sandbox: an authorized caller, including a remote caller, can request writes with the daemon process’s filesystem permissions. Prefer an absolute `path` — relative ones resolve against the daemon's cwd, which is not the client's. See [docs/protocol.md](docs/protocol.md) §7.
- `upload` passes caller-supplied `files` paths as-is to Chrome `DOM.setFileInputFiles`. There is no Downloads (or other) path sandbox: the product is attaching user-specified local files — including project files — to a page file input. A random webpage cannot `POST /command`; if an agent is tricked into uploading secrets, that is an agent/user trust issue. See [docs/protocol.md](docs/protocol.md) §7.

## How a website can opt out of CSI

A site can declare that it refuses agent operation by adding one meta tag to the **top-level document**; CSI honors it voluntarily (protocol [§4.7](docs/protocol.md)):

```html
<meta name="csi" content="disallow">
```

When matched, CSI refuses tab-aimed tools on the page (clicks, screenshots, `evaluate`, `cdp` are all blocked; `navigate` fails with `page_opt_out` after loading) and tells the agent explicitly that the site disallows automated operation. `close_tab` / `close_session` / `find_tab` / `list_tabs` still work. A `navigate` that created a new tab closes that tab itself. The check is a deterministic program check before tool execution; a page script adding/removing the meta afterwards is a known, accepted boundary. Declarations inside iframes have no effect. Normal browsing is unaffected — this constrains CSI only.

## License

[PolyForm Noncommercial 1.0.0](LICENSE) — any noncommercial purpose is permitted (personal use, research, education, charities, government...); commercial use is not licensed. If you need a commercial license, open an issue.

## Roadmap

- **0.4 Agent reliability** — done: compact YAML snapshots, a real `wait` tool, `scroll` / `hover`, full-page screenshots, and a version handshake so a stale store extension says "please update" instead of `unknown tool`. Spec: [docs/superpowers/specs/2026-03-30-agent-reliability-design.md](docs/superpowers/specs/2026-03-30-agent-reliability-design.md).
- **0.5 Autostart** — done: `csi autostart on|off` plus installer default-on, so a reboot does not leave the daemon dead.
- **0.6 Hard pages** — iframe targeting (refs carry `frameId`) is done. Still open: JS dialogs, downloads (CWS permission needed).
- **DirectCDPBackend**: connect to [obscura](https://github.com/h4ckf0r0day/obscura) — a Rust headless browser with a built-in CDP server. The daemon would talk directly to its CDP WebSocket, no Chrome extension needed, for fully headless automation alongside the current real-Chrome mode.
