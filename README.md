# secwork-hub

Open-source MCP servers, zero-dependency Python tooling, and agent infrastructure built and maintained on a live multi-agent workstation.

No hosted wrapper gimmicks, no unverified claims. Every tool below runs locally, stays inspectable, and separates offline contracts from live probes.

## Repositories

| Repository | What it does | Install / Runtime |
| --- | --- | --- |
| [opendaw-mcp](https://github.com/secwork-hub/opendaw-mcp) | 531 MCP tools for controlling openDAW with AI agents | `pip install opendaw-mcp` |
| [openindex-mcp](https://github.com/secwork-hub/openindex-mcp) | Local Shodan-style SQLite FTS5 banner index & 11 MCP tools (CT, DoH, InternetDB, keyless Shodan facets) | Python 3.10+ stdlib only (0 deps) |
| [web-check-mcp](https://github.com/secwork-hub/web-check-mcp) | Agent wrapper for [Lissy93/web-check](https://github.com/Lissy93/web-check) — 31 OSINT checks as 10 MCP tools + CLI | `pip install web-check-mcp` (0 deps) |
| [deep-research-lane](https://github.com/secwork-hub/deep-research-lane) | Self-hosted agentic deep-research loop + MCP server (`deep_research`, `deep_research_health`) with SSRF gate, prompt-injection fence, and per-claim provenance | Python stdlib + optional `curl_cffi` / `mcp` |
| [anti-slop-kit](https://github.com/secwork-hub/anti-slop-kit) | Controlled-language writing skills & deterministic linters for technical prose (EN ASD-STE100, RU GOST R 58049, DE, ES, FR) | `pip install anti-slop-kit` |
| [poolprobe](https://github.com/secwork-hub/poolprobe) | Probe and classify OpenAI-compatible LLM model pools with five-guard pruning and terminal/JSON/HTML reports | `pip install poolprobe` (0 deps) |

## Links

- Portfolio: [ameobius-ai.gitlab.io](https://ameobius-ai.gitlab.io/)
- Articles & Benchmarks: [dev.to/ameobius](https://dev.to/ameobius)
- Telegram (`producers | фабрика`): [@prfabr](https://t.me/prfabr)
- Discord: [Join server](https://discord.gg/YHzBFuXsXe)
