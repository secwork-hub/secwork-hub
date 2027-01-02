# secwork-hub

Open-source MCP servers, zero-dependency Python tooling, and agent infrastructure built and maintained on a live multi-agent workstation.

No hosted wrapper gimmicks, no unverified claims. Every tool below runs locally, stays inspectable, and separates offline contracts from live probes.

## MCP Servers

| Repository | What it does | Install / Runtime |
| --- | --- | --- |
| [opendaw-mcp](https://github.com/secwork-hub/opendaw-mcp) | 531 MCP tools for controlling openDAW with AI agents | `pip install opendaw-mcp` |
| [openindex-mcp](https://github.com/secwork-hub/openindex-mcp) | Local Shodan-style SQLite FTS5 banner index & 11 MCP tools (CT, DoH, InternetDB, keyless Shodan facets) | Python 3.10+ stdlib only (0 deps) |
| [web-check-mcp](https://github.com/secwork-hub/web-check-mcp) | Agent wrapper for [Lissy93/web-check](https://github.com/Lissy93/web-check) — 31 OSINT checks as 10 MCP tools + CLI. [Sample snapshot](https://ameobius-ai.gitlab.io/tools/web-check-mcp/demo.html) | `pip install web-check-mcp` (0 deps) |
| [deep-research-lane](https://github.com/secwork-hub/deep-research-lane) | Self-hosted agentic deep-research loop + MCP server (`v0.2.0`: `deep_research`, `deep_research_health`, `check_url_ssrf`, `audit_provenance`) with 3-layer SSRF gate (`--check-url`), nonce prompt-injection fence, and per-claim provenance auditor (`--audit-markdown`). [Sample dossier](https://ameobius-ai.gitlab.io/tools/deep-research-lane/demo.html) | `pip install .` (0 core deps; optional `curl_cffi` / `mcp`) |
| [ard-kit](https://github.com/secwork-hub/ard-kit) | Local Agentic Resource Discovery (ARD) catalog builder, CLI, and stdio MCP server (search, inspect, trust verdict) | Python 3.10+ stdlib only (0 deps) |

## Agent & Engineering Kits

| Repository | What it does | Install / Runtime |
| --- | --- | --- |
| [mcp-budget](https://github.com/secwork-hub/mcp-budget) | Zero-dependency Rust CLI, GitHub Action & GitLab Code Quality (`v1.1.0`): audits MCP/Skills/Rules token budgets, cross-file duplicate rules (`reclaimable_tokens`), USD context burn (`--cost-per-1m`), `SARIF 2.1.0` (`--format sarif`), GitLab CQ (`--format gitlab-cq`), IDE diagnostics (`--format diagnostics`), session traces (`--trace`), redacted secrets. [Live demo](https://ameobius-ai.gitlab.io/tools/mcp-budget/demo.html) | `cargo install --path .` or `uses: secwork-hub/mcp-budget@v1.1.0` (0 deps, 66/66 tests) |
| [tg-slopcheck-serverless](https://github.com/secwork-hub/tg-slopcheck-serverless) | Zero-dependency RU/EN AI-slop checker bot v2.2 (chat `/compare`, `telegram`/`habr`/`devto` publication presets, safe auto-cleanup, Markdown/code-aware, Mini App) for Telegram Serverless (`@tgcloud/cli`) | Live: [`@prfabr_slopcheck_bot`](https://t.me/prfabr_slopcheck_bot) |
| [audio-pack-qc](https://github.com/secwork-hub/audio-pack-qc) | Zero-dependency Rust CLI & GitHub Action (`v0.6.0`) for offline audio release pack QC (WAV BS.1770-4 LUFS, true peak, silence, stereo phase, JPEG/PNG covers, `--compare` mastering diff, `--format sarif`, `podcast`/`youtube` presets, `--init-config`, `--format html`) | `cargo build --release` or `uses: secwork-hub/audio-pack-qc@v0.6.0` (0 deps) |
| [anti-slop-kit](https://github.com/secwork-hub/anti-slop-kit) | Controlled-language writing skills & deterministic linters for technical prose (EN ASD-STE100, RU GOST R 58049, DE, ES, FR) | `pip install anti-slop-kit` |
| [anti-slop-vision](https://github.com/secwork-hub/anti-slop-vision) | Prompt hygiene templates, visual-cliche lists, rubric acceptance, and DSG image checks | Docs + templates |
| [cfg-guard](https://github.com/secwork-hub/cfg-guard) | Guard config edits with `flock` + content-hash precondition and a Linux `inotify` witness | `pip install cfg-guard` |
| [ub-mode-kit](https://github.com/secwork-hub/ub-mode-kit) | Four agent skills + exit-code gate combining complexity, duplication, and mutation checks | Python CLI + skills |

## Links

- Portfolio: [ameobius-ai.gitlab.io](https://ameobius-ai.gitlab.io/)
- Articles & Benchmarks: [dev.to/ameobius](https://dev.to/ameobius)
- Live Bot (AI-Slop Checker): [@prfabr_slopcheck_bot](https://t.me/prfabr_slopcheck_bot)
- Telegram (`producers | фабрика`): [@prfabr](https://t.me/prfabr)
- Discord: [Join server](https://discord.gg/YHzBFuXsXe)
