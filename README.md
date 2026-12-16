<div align="center">
  <img src="./assets/banner.svg" alt="Batuhan — local-first developer tools for the AI era" width="100%" />
  <img src="./assets/pills.svg" alt="TypeScript, Python, MCP, offline-first, Apache-2.0" width="100%" />
</div>

# Hi, I'm Batuhan

I build **local-first developer tools** for the AI era: CLIs and MCP servers that keep source code, secrets, and webhooks on your machine.

I care about tools that are **small, offline by default, secure by design, and documented like products** — not demos.

**English** · [Türkçe](./README.tr.md) · [Website](https://kodyazicam.github.io/KodYazicam/)

[Flagship tools](#flagship-tools) · [Why local-first](#why-local-first) · [Also building](#also-building) · [Toolbox](#toolbox) · [How I work](#how-i-work) · [Contact](#contact)

## Flagship tools

| Project | What it does | Install |
| --- | --- | --- |
| **[ctxpack](https://github.com/KodYazicam/ctxpack)** | Packs a repository into an LLM-ready prompt. Respects `.gitignore`, budgets tokens, redacts secrets. Ships an MCP server. | `npm i -g @kodyazicam/ctxpack` |
| **[envsentinel](https://github.com/KodYazicam/envsentinel)** | Validates `.env` against a JSON schema, scans for leaked secrets, and generates `.env.example` plus TypeScript types. | `npm i -g @kodyazicam/envsentinel` |
| **[svgforge](https://github.com/KodYazicam/svgforge)** | Generates README banners, cards, and stats as committed SVG files. 32 card types, 22 themes, no render service. | `npm i -g @kodyazicam/svgforge` |
| **[hookyard](https://github.com/KodYazicam/hookyard)** | Inspects, verifies, and replays webhooks locally. GitHub, Stripe, Slack, and Discord signatures; SSRF-safe replay. | [Source install](https://github.com/KodYazicam/hookyard#install) |

All four are **Apache-2.0**, **offline-first**, and **scriptable**. `ctxpack`, `envsentinel`, and `hookyard` also expose MCP servers for AI agents.

> **In progress:** a single `kodyaz` entry point that exposes the suite as one CLI and one MCP server. See the [suite architecture](./docs/SUITE.md).

<div align="center">
  <img src="./assets/terminal.svg" alt="Terminal: ctxpack, envsentinel, hookyard, svgforge" width="100%" />
</div>

## Why local-first?

- **Your code stays yours.** No upload, no account, no telemetry.
- **Works when the network does not.** Air-gapped machines, CI runners, locked-down laptops.
- **Composable by design.** Plain files in, plain files out. Every tool is scriptable.
- **Agent-ready.** MCP lets Claude, Cursor, and other clients call the tools directly.

## Also building

| Project | Status | What it is |
| --- | --- | --- |
| **[sparkcord](https://github.com/KodYazicam/sparkcord)** | beta | File-based Discord.js v14 framework with slash + prefix commands, cooldowns, permissions, and a validator. |
| **[LogYazicam](https://github.com/KodYazicam/LogYazicam)** | active · v2.0.0 | Self-hosted Discord logging bot with per-guild routing, filters, 88 event keys, 24 groups, 18 UI packs, per-event overrides, SQLite config, and Docker. |
| **[discord-music-panel](https://github.com/KodYazicam/discord-music-panel)** | stable | Self-hosted multi-bot Discord music panel with a React dashboard. |
| **[KodYazar-Bot](https://github.com/KodYazicam/KodYazar-Bot)** | active | All-in-one Discord server bot: announcements, backups, auto/reaction roles, temp voice, moderation, staff tracking, logging. Local-first, SQLite, TR/EN. |
| **[Stribog-Bot](https://github.com/KodYazicam/Stribog-Bot)** | active | Discord.js v14 bot with moderation, per-guild economy, leveling, giveaways, tickets, and SQLite storage. |
| **[awesome-developer-portfolios](https://github.com/KodYazicam/awesome-developer-portfolios)** | community | Curated list of developer portfolios. MIT, contributions welcome. |

## Contribution stats

As of 2026-12-16. Counts are authored by me across all repositories; historical work is included.

**Pull requests:** 692 total · 674 merged

| # | Repository | PRs |
| ---: | --- | ---: |
| 1 | [sparkcord](https://github.com/KodYazicam/sparkcord) | 113 |
| 2 | [ctxpack](https://github.com/KodYazicam/ctxpack) | 91 |
| 3 | [LogYazicam](https://github.com/KodYazicam/LogYazicam) | 84 |
| 4 | [hookyard](https://github.com/KodYazicam/hookyard) | 65 |
| 5 | [Stribog-Bot](https://github.com/KodYazicam/Stribog-Bot) | 55 |

<sub>Also at 54: `discord-music-panel`; at 53: `envsentinel`; at 37: `KodYazar-Bot`; at 32: `awesome-developer-portfolios`; at 22: `KodYazicam`; at 19: `svgforge`; at 18: `KY-GamePlayer`; at 17: `wabot-aq`; at 16: `libredb/libredb-studio`; at 3: `libredb/libredb-database`; at 1: `TurkMinecraft`; 12 further PRs across 11 upstream repositories.</sub>

**Issues:** 533 total · 3 open

| # | Repository | Issues |
| ---: | --- | ---: |
| 1 | [LogYazicam](https://github.com/KodYazicam/LogYazicam) | 85 |
| 2 | [hookyard](https://github.com/KodYazicam/hookyard) | 63 |
| 3 | [ctxpack](https://github.com/KodYazicam/ctxpack) | 57 |
| 4 | [Stribog-Bot](https://github.com/KodYazicam/Stribog-Bot) | 55 |
| 5 | [sparkcord](https://github.com/KodYazicam/sparkcord) | 53 |

<sub>Also at 53: `discord-music-panel`; at 44: `envsentinel`; at 31: `KodYazar-Bot`; at 25: `awesome-developer-portfolios`; at 18: `svgforge`; at 17: `wabot-aq`; at 16: `KY-GamePlayer`; at 15: `KodYazicam`; at 1: `libredb/libredb-studio`.</sub>

<sub>Open: <a href="https://github.com/search?q=user%3AKodYazicam+is%3Aissue+is%3Aopen&amp;type=issues">all open issues</a>.</sub>


---

## Toolbox

- **Languages:** TypeScript · JavaScript · Python · SQL
- **Backend:** Node.js · FastAPI · SQLite · REST · WebSockets
- **Frontend:** React · Tailwind CSS · PySide6
- **Tooling:** Docker · GitHub Actions · pytest · Vitest · Linux

Currently deepening: PostgreSQL, Redis, and production observability.

## How I work

- **Docs are part of the product.** Every repo ships install steps, examples, limits, and troubleshooting.
- **Security is a feature.** Secret redaction, HMAC verification, SSRF guards, and local-only defaults.
- **Small surfaces.** Prefer one sharp CLI over a platform that does everything.
- **No fake metrics.** If something is not published, the README says so.
- **Responsible automation.** Read the [policy](./ETHICS.md).

<div align="center">
  <img src="./assets/quote.svg" alt="Ship tools that work offline." width="100%" />
</div>

## Contributing

Open issues and discussions are the fastest way in:

- [ctxpack](https://github.com/KodYazicam/ctxpack/issues)
- [envsentinel](https://github.com/KodYazicam/envsentinel/issues)
- [svgforge](https://github.com/KodYazicam/svgforge/issues)
- [sparkcord](https://github.com/KodYazicam/sparkcord/issues)

## Contact

- Open an issue or discussion in the relevant repository.
- For security reports, use the `SECURITY.md` in that repository.
- GitHub: [@KodYazicam](https://github.com/KodYazicam)
- Website: [kodyazicam.github.io/KodYazicam](https://kodyazicam.github.io/KodYazicam/)

<sub>Profile assets are generated locally with <a href="https://github.com/KodYazicam/svgforge">svgforge</a> · Content licensed <a href="./LICENSE">CC-BY-4.0</a>.</sub>


<sub>Contributions (UTC+3) · 2026-12-16: **728** · 2026-12-15: **221** · total: **2,967**</sub>
