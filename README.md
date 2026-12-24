# KitLocal Explore — Open AI & Developer Catalog

[![Explore Live](https://img.shields.io/badge/Live%20Catalog-kitlocal.dev%2Fexplore-2548e0?style=flat-square)](https://kitlocal.dev/explore)
[![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-16a34a?style=flat-square)](./CONTRIBUTING.md)
[![GitHub Sponsors](https://img.shields.io/badge/Sponsor-GitHub%20Sponsors-db2777?style=flat-square&logo=githubsponsors)](https://github.com/sponsors/duc99nd)
[![Support KitLocal](https://img.shields.io/badge/Support-kitlocal.dev%2Fsupport-1f41d8?style=flat-square)](https://kitlocal.dev/sponsor)

This public repository holds the curated, daily-synced dataset that powers **[KitLocal Explore](https://kitlocal.dev/explore)** — an open directory of high-signal **MCP servers, Agent Skills, AI prompts, coding tools, SDKs/libraries, templates, plugins, and engineering workflows**.

Instead of keeping resource lists buried in private bookmarks or stale blog posts, everything here lives as structured, human-reviewed YAML files, verified with SHA-256 checksums, and synced daily with fresh upstream metadata.

[![KitLocal Explore: search across MCP servers, agent skills, prompts and workflows](.github/assets/explore.png)](https://kitlocal.dev/explore)

---

## What's Inside

| Path | Description |
| --- | --- |
| `resources/mcp/` | Verified Model Context Protocol (MCP) servers with client config snippets & source evidence |
| `resources/skill/` | Curated Agent Skills for Claude Code, Codex, Gemini CLI, Cursor & Copilot |
| `resources/prompt/` | Structured, reusable engineering prompts |
| `resources/tool/` | AI coding assistants, CLIs, and developer tools |
| `resources/library/` | AI & agent SDKs/frameworks (TypeScript, Python, Java, etc.) |
| `resources/template/` | Project rules, `CLAUDE.md` / `AGENTS.md`, and workspace starters |
| `resources/workflow/` | End-to-end engineering & AI-assisted SDLC workflows |
| `resources/plugin/` | Curated IDE & agent plugins/extensions |
| `config/skills-sources.json` | Public GitHub repositories indexed automatically into the Agent Skills directory |
| `config/sources.yaml` | Upstream GitHub / npm / MCP Registry metadata sources refreshed daily |
| `manifest.json` & `versions/` | Auto-generated, SHA-256-verified snapshots published by the daily sync job *(do not edit manually)* |

---

## Contribute via Pull Request or Issue

Contributions are warmly welcome! Whether you maintain an **MCP server**, authored a useful **Agent Skill**, or want to share a battle-tested **prompt / workflow / library**, you have two easy ways to contribute:

### Option 1: Open a Pull Request (fastest)
1. Fork this repository and create a branch from `published`.
2. Add a new YAML file under `resources/<type>/<slug>.yaml` (copy an existing entry of the same type as a template) — or add a public skill repository to `config/skills-sources.json`.
3. Open a Pull Request using the structured PR template with real upstream links (`sourceUrl` / `docsUrl`) and license info.
4. Once merged into `published`, the daily sync job automatically validates, builds a SHA-256-verified snapshot, and publishes your contribution live to **[kitlocal.dev/explore](https://kitlocal.dev/explore)**.

### Option 2: Open a Structured Issue
Prefer not to edit YAML directly? Use our pre-filled GitHub Issue Forms:
- **[Suggest a Resource](https://github.com/duc99nd/kitlocal-explore-data/issues/new/choose)** — propose a new MCP server, skill, prompt, tool, library, template, workflow, or plugin.
- **[Report Broken Link / Fix Metadata](https://github.com/duc99nd/kitlocal-explore-data/issues/new?template=06-update-or-fix.yml)** — flag dead links, outdated snippets, license fixes, or removal requests.

See **[CONTRIBUTING.md](./CONTRIBUTING.md)** for full schema guidelines and examples.

---

## Sponsor & Support KitLocal

**[KitLocal](https://kitlocal.dev)** is a free, privacy-first suite of **580+ tools** (480+ running 100% locally in your browser with WebAssembly & WebGPU — zero sign-up, zero ad networks, zero tracking pop-ups) plus this open Explore catalog.

If KitLocal saves you time — or your team wants to reach developers ethically — consider supporting the project:

- **GitHub Sponsors (Global · 0% personal fee):** [github.com/sponsors/duc99nd](https://github.com/sponsors/duc99nd)
- **Individual Support (GitHub Sponsors & instant Vietnam VietQR):** [kitlocal.dev/sponsor](https://kitlocal.dev/sponsor)
- **Company Sponsorships (1 static, cookie-free HTML card):** [kitlocal.dev/advertise](https://kitlocal.dev/advertise)
- **Contribute for free:** Open a [Pull Request](./CONTRIBUTING.md) or [Issue](https://github.com/duc99nd/kitlocal-explore-data/issues/new/choose) right here
- **Contact:** `contact@kitlocal.dev`

---

## License

The catalog is licensed under [Creative Commons Attribution 4.0 International](LICENSE) (CC BY 4.0). You may copy, adapt and reuse it, also commercially, if you credit **KitLocal Explore** with a link to [kitlocal.dev/explore](https://kitlocal.dev/explore).

This does not change the license of the listed projects. Each entry's `license` field names the upstream license, and entries marked `originalContent: false` contain third-party text that stays under that license.
