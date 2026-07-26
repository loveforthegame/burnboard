# BurnBoard

A single-file dashboard for Claude Code token usage. Open it in Chrome, point it at your local `~/.claude/projects` folder, and get an honest read on your burn rate — before you hit a rate limit, not after.

## Demo

https://gist.github.com/user-attachments/assets/57507cd9-2c3e-4f67-95b7-1fd61a2ceabf

## The problem

Claude Code doesn't tell you where you stand against your weekly cap until you're already rate-limited mid-session. BurnBoard answers the question you actually have — "is now a good time to start a session, or should I wait?" — by reading your own local session history and turning it into a forecast, plus the usual dashboard fare: daily burn, when you tend to work, which model is eating your budget, and where the waste is.

## What it does

- **Start Check** — a single go/no-go read on whether to open Claude Code right now, based on your current window and weekly pace.
- **Charts** — daily burn, a when-you-work heatmap, model split (opus/sonnet/haiku/fable), and top projects by token volume.
- **Smart insights** — plain-language call-outs for wasteful patterns (e.g. runaway sessions, poor cache usage) with copyable fixes, not just numbers.
- **Session drill-down** — expand any recent session to see turn-by-turn token growth.
- **History** — monthly, weekly, and billing-cycle views with CSV export.
- **Multi-account support** — tag usage by account and split history accordingly.
- **Token efficiency tips** — a set of practical tips that personalize once you have enough data.

## Architecture

BurnBoard is intentionally a single `.html` file — no build step, no framework, no install. Open it, and it runs.

- **File System Access API** (`showDirectoryPicker`) reads your `~/.claude/projects` folder directly in the browser.
- **IndexedDB** is the only storage layer — parsed sessions live in your browser, nothing is uploaded anywhere.
- **Chart.js** renders the charts; **Motion** (the framework-agnostic sibling of Framer Motion, loaded via CDN) drives interaction animation — chosen specifically because it works without pulling in React.

No server, no account, no network calls once the page loads. That's not a privacy footnote, it's the actual design constraint: everything after "pick a folder" has to work fully offline.

## Tradeoffs worth knowing about

- **Single-file architecture** trades conventional code organization for zero-install shareability — you can hand someone this one file and they're running it.
- **File System Access API is Chromium-only.** Firefox and Safari can't grant folder access this way, so the app detects that and degrades to a clear "unsupported browser" state rather than failing silently.
- **Incremental sync** only re-reads files that changed since the last visit (by modified time), so repeat syncs on a large project history stay fast instead of re-parsing everything.
- **Weekly cap numbers are a community-sourced estimate.** Anthropic doesn't publish the exact usage-to-cap conversion, so the forecast is deliberately labeled as an estimate rather than presented as an authoritative number.

## Testing

Two tiers, both plain Node with no framework:

- **Unit tests** (`burnboard.test.js`) pull the pure calculation functions (token math, insight triggers, billing-cycle logic) out of the HTML and assert against them directly.
- **Smoke test** (`burnboard.smoke.js`) does something unit tests can't: it loads the actual shipped inline `<script>` block, stubs the DOM and IndexedDB, and confirms the real file boots to a working screen. This exists because a real bug shipped once where every unit test was green but the page itself was blank — a load-order error that only shows up when the real file actually runs. Now every change is checked against the real file, not just its logic in isolation.

## Getting started

Open `burnboard.html` in Chrome or Edge, and select your `~/.claude/projects` folder when prompted. That's it — no install, no config.
