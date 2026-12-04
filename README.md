# MCP Bloat Leaderboard

**Snapshot 2026-12-01 (Pacific)** · 15 public MCP servers, ranked heaviest first.

Turn-1 token tax is how many tokens a server's tool definitions (name, description, input schema) add to your very first prompt, before you type anything.  
It is a fixed cost every conversation pays up front, and it recurs on each turn that re-sends the tool list. All numbers are static estimates.

| Rank | Server | Tools | Turn-1 Tokens | Tokens / Tool | Boilerplate % | $/1k Turns (Uncached / Cached)\* | Version |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | [GitHub MCP Server (all documented toolsets)](https://github.com/github/github-mcp-server/tree/9b7b2007fe2062f6ecc4e39b25404eac60f5f5da/pkg/github/__toolsnaps__) | 96 | 23,957 | 250 | 15.2% | $47.91 / $2.44 | `9b7b200` |
| ↳ unranked | *[GitHub MCP Server, default toolsets only (fair comparison)](https://github.com/github/github-mcp-server/tree/9b7b2007fe2062f6ecc4e39b25404eac60f5f5da/pkg/github/__toolsnaps__)* ¹ | 45 | 10,661 | 237 | 16.9% | $21.32 / $1.09 | `9b7b200` |
| 2 | [Grafana MCP (grafana/mcp-grafana)](https://github.com/grafana/mcp-grafana/tree/v1.6.3) | 81 | 20,384 | 252 | 6.8% | $40.77 / $2.08 | `v1.6.3` |
| 3 | [Notion MCP Server (official, local)](https://github.com/makenotion/notion-mcp-server/tree/cf16e5c20bfbfb98ecec1227f210ef0ae3abebe5) | 24 | 17,161 | 715 | 1.6% | $34.32 / $1.75 | `2.6.1` |
| 4 | [Firecrawl MCP](https://github.com/firecrawl/firecrawl-mcp-server) | 28 | 12,855 | 459 | 3.5% | $25.71 / $1.31 | `3.42.0` |
| 5 | [Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp/tree/8dd516e3de26ee159a51dae2f3ed58db92ced72a) | 33 | 6,922 | 210 | 11.6% | $13.84 / $0.71 | `1.14.0` |
| 6 | [Playwright MCP (Microsoft)](https://github.com/microsoft/playwright-mcp/tree/2337aff0213d28db41d3e3daf48cee19b3d0bd82) | 25 | 3,938 | 158 | 7.1% | $7.88 / $0.40 | `0.0.86` |
| 7 | [Filesystem MCP (modelcontextprotocol/servers)](https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem) | 16 | 2,925 | 183 | 9.4% | $5.85 / $0.30 | `2.4.1` |
| 8 | [Terraform MCP Server (HashiCorp)](https://github.com/hashicorp/terraform-mcp-server/tree/v1.4.1) | 9 | 1,813 | 201 | 9.5% | $3.63 / $0.18 | `v1.4.1` |
| 9 | [Memory MCP (modelcontextprotocol/servers)](https://github.com/modelcontextprotocol/servers/tree/main/src/memory) | 9 | 1,736 | 193 | 10.4% | $3.47 / $0.18 | `2.2.2` |
| 10 | [Everything reference server](https://github.com/modelcontextprotocol/servers/tree/main/src/everything) | 16 | 1,721 | 108 | 0.0% | $3.44 / $0.18 | `2.4.0` |
| 11 | [Git MCP (modelcontextprotocol/servers)](https://pypi.org/project/mcp-server-git/2026.11.27/) | 14 | 1,525 | 109 | 11.9% | $3.05 / $0.16 | `2026.11.27` |
| 12 | [Postgres MCP Pro (crystaldba)](https://github.com/crystaldba/postgres-mcp/tree/03c9b31684c178dff0a4139811626411083cebf6) | 9 | 1,174 | 130 | 9.3% | $2.35 / $0.12 | `03c9b31` |
| 13 | [Context7 MCP (Upstash)](https://github.com/upstash/context7) | 2 | 1,136 | 568 | 0.0% | $2.27 / $0.12 | `4.9.2` |
| 14 | [Exa MCP Server](https://github.com/exa-labs/exa-mcp-server/tree/f23db31f02fe69b65bf2adf4df4f60c265445cb8) | 2 | 412 | 206 | 0.0% | $0.82 / $0.04 | `3.5.1` |
| 15 | [Fetch MCP (modelcontextprotocol/servers)](https://pypi.org/project/mcp-server-fetch/2026.11.27/) | 1 | 296 | 296 | 0.0% | $0.59 / $0.03 | `2026.11.27` |

¹ GitHub's out-of-the-box install only enables its default toolsets (context, repos, issues, pull_requests, users). That row is the fair like-for-like number; the ranked GitHub row is every documented toolset switched on.

\* Representative pricing: standard tier, $2.00/M input and $0.10/M cached (Claude Sonnet 5.5 & gpt-6.2-sol). Per 1,000 turns, input tokens only; cached = 1 uncached turn + 999 cache hits. All four vendors are in the pricing breakdown below.

> **Want your MCP server benchmarked in next week's pull, or want to cut this turn-1 schema tax without rewriting your tools?** [Submit your MCP repo here](https://github.com/parrot-software-bc/mcp-bloat-leaderboard/issues/new?title=Benchmark+Request:+&body=GitHub+Repo+URL:), or test your stack with Polydyno at [polycracker.dev](https://polycracker.dev).

<details>
<summary>Full Multi-Vendor Pricing Breakdown (Sonnet 5.5, gpt-6.2-sol, Gemini 4 Neon, grok-4.7)</summary>

| Server | Turn-1 Tokens | Sonnet 5.5 $/1k turns (uncached / cached) | gpt-6.2-sol $/1k turns (uncached / cached) | Gemini 4 Neon $/1k turns (uncached / cached) | grok-4.7 $/1k turns (uncached / cached) |
|---|---:|---:|---:|---:|---:|
| GitHub MCP Server (all documented toolsets) | 23,957 | $47.91 / $2.44 | $47.91 / $2.44 | $71.87 / $3.66 | $47.91 / $12.01 |
| *GitHub MCP Server, default toolsets only (fair comparison)* ¹ | 10,661 | $21.32 / $1.09 | $21.32 / $1.09 | $31.98 / $1.63 | $21.32 / $5.35 |
| Grafana MCP (grafana/mcp-grafana) | 20,384 | $40.77 / $2.08 | $40.77 / $2.08 | $61.15 / $3.12 | $40.77 / $10.22 |
| Notion MCP Server (official, local) | 17,161 | $34.32 / $1.75 | $34.32 / $1.75 | $51.48 / $2.62 | $34.32 / $8.61 |
| Firecrawl MCP | 12,855 | $25.71 / $1.31 | $25.71 / $1.31 | $38.56 / $1.96 | $25.71 / $6.45 |
| Chrome DevTools MCP | 6,922 | $13.84 / $0.71 | $13.84 / $0.71 | $20.77 / $1.06 | $13.84 / $3.47 |
| Playwright MCP (Microsoft) | 3,938 | $7.88 / $0.40 | $7.88 / $0.40 | $11.81 / $0.60 | $7.88 / $1.97 |
| Filesystem MCP (modelcontextprotocol/servers) | 2,925 | $5.85 / $0.30 | $5.85 / $0.30 | $8.78 / $0.45 | $5.85 / $1.47 |
| Terraform MCP Server (HashiCorp) | 1,813 | $3.63 / $0.18 | $3.63 / $0.18 | $5.44 / $0.28 | $3.63 / $0.91 |
| Memory MCP (modelcontextprotocol/servers) | 1,736 | $3.47 / $0.18 | $3.47 / $0.18 | $5.21 / $0.27 | $3.47 / $0.87 |
| Everything reference server | 1,721 | $3.44 / $0.18 | $3.44 / $0.18 | $5.16 / $0.26 | $3.44 / $0.86 |
| Git MCP (modelcontextprotocol/servers) | 1,525 | $3.05 / $0.16 | $3.05 / $0.16 | $4.58 / $0.23 | $3.05 / $0.76 |
| Postgres MCP Pro (crystaldba) | 1,174 | $2.35 / $0.12 | $2.35 / $0.12 | $3.52 / $0.18 | $2.35 / $0.59 |
| Context7 MCP (Upstash) | 1,136 | $2.27 / $0.12 | $2.27 / $0.12 | $3.41 / $0.17 | $2.27 / $0.57 |
| Exa MCP Server | 412 | $0.82 / $0.04 | $0.82 / $0.04 | $1.24 / $0.06 | $0.82 / $0.21 |
| Fetch MCP (modelcontextprotocol/servers) | 296 | $0.59 / $0.03 | $0.59 / $0.03 | $0.89 / $0.05 | $0.59 / $0.15 |

</details>

<details>
<summary>Heaviest Tools per Server (Top 5)</summary>

- **GitHub MCP Server (all documented toolsets)**: `projects_write` (1,567), `custom_properties_write` (819), `issue_write` (793), `repository_ruleset_read` (783), `create_repository_ruleset` (730)
- **Grafana MCP (grafana/mcp-grafana)**: `alerting_manage_rules` (1,358), `update_dashboard` (995), `query_loki_logs` (794), `alerting_manage_silences` (748), `get_panel_image` (583)
- **Notion MCP Server (official, local)**: `API-update-page-markdown` (1,268), `API-post-search` (1,083), `API-patch-page` (876), `API-post-page` (806), `API-query-data-source` (756)
- **Firecrawl MCP**: `firecrawl_search` (2,025), `firecrawl_agent` (1,553), `firecrawl_scrape` (921), `firecrawl_crawl` (904), `firecrawl_interact` (876)
- **Chrome DevTools MCP**: `emulate` (577), `get_css_styles` (459), `set_logpoints` (449), `evaluate_script` (431), `list_console_messages` (313)
- **Playwright MCP (Microsoft)**: `browser_take_screenshot` (327), `browser_emulate_media` (254), `browser_find` (250), `browser_fill_form` (230), `browser_drop` (213)
- **Filesystem MCP (modelcontextprotocol/servers)**: `edit_file` (338), `directory_tree` (315), `search_files` (302), `read_text_file` (239), `append_file` (188)
- **Terraform MCP Server (HashiCorp)**: `search_provider_docs` (475), `get_provider_capabilities` (299), `search_modules` (199), `search_policies` (187), `get_latest_module_version` (165)
- **Memory MCP (modelcontextprotocol/servers)**: `search_nodes` (290), `open_nodes` (231), `read_graph` (229), `delete_relations` (206), `create_entities` (198)
- **Everything reference server**: `gzip-file-as-resource` (244), `get-header-params` (179), `trigger-log-messages` (132), `trigger-resource-update` (128), `trigger-list-changed` (120)
- **Git MCP (modelcontextprotocol/servers)**: `git_log` (357), `git_branch` (191), `git_merge` (148), `git_create_branch` (127), `git_remote` (97)
- **Postgres MCP Pro (crystaldba)**: `explain_query` (319), `analyze_db_health` (197), `analyze_query_indexes` (139), `get_top_queries` (129), `get_object_details` (114)
- **Context7 MCP (Upstash)**: `resolve-library-id` (572), `query-docs` (564)
- **Exa MCP Server**: `web_search_exa` (253), `web_fetch_exa` (159)
- **Fetch MCP (modelcontextprotocol/servers)**: `fetch` (296)

</details>

<details>
<summary>Methodology, Pricing Rates &amp; Exclusions</summary>

- **Turn-1 tokens**: tiktoken `o200k_base` count of compact JSON `{name, description, inputSchema}` per tool, summed. An estimate: it leaves out outputSchema, annotations and host wrapper text, and other vendors' tokenizers differ by roughly 10-20%.
- **Tokens / Tool**: turn-1 tokens divided by tool count, rounded. High with few tools = heavy per-tool schemas; high with many tools = sheer tool count.
- **Boilerplate %**: tokens in repeated top-level parameter definitions (same name and identical schema in 2+ tools, first copy not counted) plus repeated tool-description sentences, over turn-1 tokens. A conservative lower bound.
- **$ per 1k turns**: input tokens only, assuming the whole tool list is re-sent each of 1,000 turns. Cached = 1 uncached turn + 999 cache-hit turns, cache-write premiums ignored.
- **Rates** (standard tier, short context): Anthropic Claude Sonnet 5.5: $2.0/M input, $0.1/M cached; OpenAI gpt-6.2-sol: $2.0/M input, $0.1/M cached; Google gemini-4-neon (Standard): $3.0/M input, $0.15/M cached; xAI grok-4.7 (&lt;200k prompt): $2.0/M input, $0.5/M cached.
- Tool lists are what each server advertises with no credentials and default settings. Servers with optional capability flags may expose more. Versions are the latest npm / PyPI release, Go tag or main-branch commit at run time.

**Swaps and exclusions**

- **Supabase MCP (supabase-community/supabase-mcp)** swapped out: server refuses to start without a personal access token, so no tool list without a login/key. Replaced by Exa MCP Server (exa-labs/exa-mcp-server).
- **Sentry MCP (getsentry/sentry-mcp)** swapped out: stdio server exits with 'Not authenticated' until you log in. Replaced by Everything reference server (modelcontextprotocol/servers).

</details>

<details>
<summary>Provenance &amp; Exact Commits Measured</summary>

| Server | Version / commit | How the tool list was obtained |
|---|---|---|
| GitHub MCP Server (all documented toolsets) | `9b7b2007fe2062f6ecc4e39b25404eac60f5f5da` | latest main commit; the tools listed in the README's tool list (all toolsets), read from pkg/github/__toolsnaps__/&lt;tool&gt;.snap (feature-flag/alternate variants in that folder excluded) |
| Grafana MCP (grafana/mcp-grafana) | `v1.6.3` | go install @latest, stdio tools/list, no Grafana URL or token |
| Notion MCP Server (official, local) | `cf16e5c20bfbfb98ecec1227f210ef0ae3abebe5` | stdio tools/list, no NOTION_TOKEN set |
| Firecrawl MCP | `3.42.0` | stdio tools/list, no API key set |
| Chrome DevTools MCP | `8dd516e3de26ee159a51dae2f3ed58db92ced72a` | stdio tools/list, no browser launched |
| Playwright MCP (Microsoft) | `2337aff0213d28db41d3e3daf48cee19b3d0bd82` | stdio tools/list, default capabilities, no browser launched |
| Filesystem MCP (modelcontextprotocol/servers) | `2.4.1` | stdio tools/list with an empty allowed directory |
| Terraform MCP Server (HashiCorp) | `v1.4.1` | go install @latest, stdio tools/list, no token |
| Memory MCP (modelcontextprotocol/servers) | `2.2.2` | stdio tools/list |
| Everything reference server | `2.4.0` | stdio tools/list |
| Git MCP (modelcontextprotocol/servers) | `2026.11.27` | stdio tools/list from the PyPI release |
| Postgres MCP Pro (crystaldba) | `03c9b31684c178dff0a4139811626411083cebf6` | latest main commit installed from source (the PyPI 0.3.0 release has an unsatisfiable pglast pin); stdio tools/list with a placeholder localhost URI, no database or credentials |
| Context7 MCP (Upstash) | `4.9.2` | stdio tools/list, no API key |
| Exa MCP Server | `f23db31f02fe69b65bf2adf4df4f60c265445cb8` | stdio tools/list only; no key, no Exa API call made |
| Fetch MCP (modelcontextprotocol/servers) | `2026.11.27` | stdio tools/list from the PyPI release |
| GitHub MCP Server, default toolsets only (fair comparison) | `9b7b2007fe2062f6ecc4e39b25404eac60f5f5da` | default toolsets only: Context, Repositories, Issues, Pull Requests, Users |

</details>
