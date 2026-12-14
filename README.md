# MCP Bloat Leaderboard

**Snapshot 2026-12-14 (Pacific)** · **[View Interactive Leaderboard →](https://ecu.polycracker.dev/leaderboard/)** · 15 public MCP servers, ranked heaviest first.

Turn-1 token tax is how many tokens a server's tool definitions (name, description, input schema) add to your very first prompt, before you type anything.  
It is a fixed cost every conversation pays up front, and it recurs on each turn that re-sends the tool list. All numbers are static estimates.

| Rank | Server | Tools | Turn-1 Tokens | Tokens / Tool | Peak / Avg | Boilerplate % | Uncached $/20 turns\* | Warm cache $/20 turns\* | Version |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---|
| 1 | [GitHub MCP Server (all documented toolsets)](https://github.com/github/github-mcp-server/tree/f5e452b455dea3a18ff0a1db53e8e5881e66e888/pkg/github/__toolsnaps__) | 97 | 24,287 | 250 | 6.26x | 15.1% | $0.971 | $0.107 | `f5e452b` |
| ↳ unranked | *[GitHub MCP Server, default toolsets only (fair comparison)](https://github.com/github/github-mcp-server/tree/f5e452b455dea3a18ff0a1db53e8e5881e66e888/pkg/github/__toolsnaps__)* ¹ | 46 | 10,991 | 239 | 3.60x | 16.7% | $0.440 | $0.048 | `f5e452b` |
| 2 | [Grafana MCP (grafana/mcp-grafana)](https://github.com/grafana/mcp-grafana/tree/v1.6.3) | 81 | 20,384 | 252 | 5.40x | 6.8% | $0.815 | $0.090 | `v1.6.3` |
| 3 | [Notion MCP Server (official, local)](https://github.com/makenotion/notion-mcp-server/tree/a4c90f62901780cf5c3a6a98a78bcc69aa67a1f7) | 24 | 17,161 | 715 | 1.77x | 1.6% | $0.686 | $0.076 | `2.6.2` |
| 4 | [Firecrawl MCP](https://github.com/firecrawl/firecrawl-mcp-server) | 28 | 13,147 | 470 | 4.35x | 2.8% | $0.526 | $0.058 | `3.43.1` |
| 5 | [Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp/tree/8c6159ed34145b0010343e89996c508dbfbdabec) | 37 | 7,587 | 205 | 2.81x | 11.5% | $0.303 | $0.033 | `1.16.0` |
| 6 | [Playwright MCP (Microsoft)](https://github.com/microsoft/playwright-mcp/tree/a01a6ab31664b05cae989d2037fa3aa373002f46) | 25 | 4,066 | 163 | 2.29x | 6.9% | $0.163 | $0.018 | `0.0.87` |
| 7 | [Filesystem MCP (modelcontextprotocol/servers)](https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem) | 16 | 2,986 | 187 | 2.14x | 9.2% | $0.119 | $0.013 | `2.4.3` |
| 8 | [Git MCP (modelcontextprotocol/servers)](https://pypi.org/project/mcp-server-git/2026.12.11/) | 14 | 1,879 | 134 | 2.73x | 18.4% | $0.075 | $0.008 | `2026.12.11` |
| 9 | [Terraform MCP Server (HashiCorp)](https://github.com/hashicorp/terraform-mcp-server/tree/v1.4.1) | 9 | 1,813 | 201 | 2.36x | 9.5% | $0.073 | $0.008 | `v1.4.1` |
| 10 | [Memory MCP (modelcontextprotocol/servers)](https://github.com/modelcontextprotocol/servers/tree/main/src/memory) | 9 | 1,769 | 197 | 1.48x | 10.2% | $0.071 | $0.008 | `2.2.3` |
| 11 | [Colibri MCP (community, standard mode)](https://github.com/t4zxxx1/colibri-mcp/tree/bad036bcc79afa7dd679fa5bc3c7abdeff7a5736) | 8 | 1,729 | 216 | 2.76x | 2.0% | $0.069 | $0.008 | `0.5.14` |
| ↳ unranked | *[Colibri MCP, code mode (CB_CODE_MODE=1)](https://github.com/t4zxxx1/colibri-mcp/tree/bad036bcc79afa7dd679fa5bc3c7abdeff7a5736) †* ² | 1 | 249 | 249 | — | 0.0% | $0.010 | $0.001 | `0.5.14` |
| 12 | [Context7 MCP (Upstash)](https://github.com/upstash/context7) | 2 | 1,209 | 604 | 1.04x | 0.0% | $0.048 | $0.005 | `4.9.9` |
| 13 | [tokenslim-mcp (Kamal Mosadegh)](https://github.com/kamalmosadegh/tokenslim-mcp) † | 4 | 639 | 160 | 1.09x | 3.1% | $0.026 | $0.003 | `1.0.0` |
| 14 | [Fetch MCP (modelcontextprotocol/servers)](https://pypi.org/project/mcp-server-fetch/2026.12.11/) † | 1 | 296 | 296 | — | 0.0% | $0.012 | $0.001 | `2026.12.11` |
| 15 | [pdf-slice (Kamal Mosadegh)](https://github.com/kamalmosadegh/pdf-slice/tree/41dc94eec0f2bd199a61ed3baa54c53d10de3289) † | 2 | 226 | 113 | 1.04x | 4.0% | $0.009 | <$0.001 | `41dc94e` |

¹ GitHub's out-of-the-box install only enables its default toolsets (context, repos, issues, pull_requests, users). That row is the fair like-for-like number; the ranked GitHub row is every documented toolset switched on.

² Colibri code mode (CB_CODE_MODE=1) exposes a single tool, browse_code. It is the same package as the ranked Colibri row, shown unranked as a companion row.

\* Input cost of the tool list over a 20-turn session at Claude Sonnet 5.5 & gpt-6.2-sol list prices: $2.00/M input, $2.50/M cache write, $0.10/M cache read. Uncached re-sends it at full price every turn; warm cache pays one turn-1 write, then 19 cache reads. Turn-1 tokens set the ranking; costs never change the order. All four vendors and the full method are in the sections below.

† Under 1,024 tokens. 1,024 is the common Anthropic/OpenAI standalone prefix minimum for caching (Gemini implicit caching needs 4,096), so these tool lists may not cache on their own. Real sessions with a system prompt or several servers usually clear it. No cost floor is applied.

Peak / Avg: heaviest tool ÷ average tool tokens; 1.00x = uniform. — = single-tool server.

> **Want your MCP server benchmarked in next week's pull, or want to cut this turn-1 schema tax without rewriting your tools?** Turn-1 counts come from our static MCP schema auditor. [Open an issue](https://github.com/parrot-software-bc/mcp-bloat-leaderboard/issues/new?title=Submit+an+MCP+Server%3A+&body=Submit+ONE+of+these+%28a+GitHub+repo+URL+or+a+public+MCP+endpoint+URL%29%3A%0A%0AGitHub+repo+URL%3A%0A%0APublic+MCP+endpoint+URL+%28Streamable+HTTP%2C+no+auth+needed%29%3A%0A%0AServer+name+%28optional%29%3A%0A%0AAnything+we+should+know+%28optional%29%3A%0A) with a GitHub repo URL or a public MCP endpoint URL, or test multi-turn tool-call drift with PolyDyno at [polycracker.dev](https://polycracker.dev).

<details>
<summary>Full Multi-Vendor Pricing Breakdown (Sonnet 5.5, gpt-6.2-sol, Gemini 4 Neon, grok-4.7)</summary>

| Server | Turn-1 Tokens | Sonnet 5.5 $/20 turns (uncached / warm) | gpt-6.2-sol $/20 turns (uncached / warm) | Gemini 4 Neon $/20 turns (uncached / warm) | grok-4.7 $/20 turns (uncached / warm) |
|---|---:|---:|---:|---:|---:|
| GitHub MCP Server (all documented toolsets) | 24,287 | $0.971 / $0.107 | $0.971 / $0.107 | $1.457 / $0.142 | $0.971 / $0.279 |
| *GitHub MCP Server, default toolsets only (fair comparison)* ¹ | 10,991 | $0.440 / $0.048 | $0.440 / $0.048 | $0.659 / $0.064 | $0.440 / $0.126 |
| Grafana MCP (grafana/mcp-grafana) | 20,384 | $0.815 / $0.090 | $0.815 / $0.090 | $1.223 / $0.119 | $0.815 / $0.234 |
| Notion MCP Server (official, local) | 17,161 | $0.686 / $0.076 | $0.686 / $0.076 | $1.030 / $0.100 | $0.686 / $0.197 |
| Firecrawl MCP | 13,147 | $0.526 / $0.058 | $0.526 / $0.058 | $0.789 / $0.077 | $0.526 / $0.151 |
| Chrome DevTools MCP | 7,587 | $0.303 / $0.033 | $0.303 / $0.033 | $0.455 / $0.044 | $0.303 / $0.087 |
| Playwright MCP (Microsoft) | 4,066 | $0.163 / $0.018 | $0.163 / $0.018 | $0.244 / $0.024 | $0.163 / $0.047 |
| Filesystem MCP (modelcontextprotocol/servers) | 2,986 | $0.119 / $0.013 | $0.119 / $0.013 | $0.179 / $0.017 | $0.119 / $0.034 |
| Git MCP (modelcontextprotocol/servers) | 1,879 | $0.075 / $0.008 | $0.075 / $0.008 | $0.113 / $0.011 | $0.075 / $0.022 |
| Terraform MCP Server (HashiCorp) | 1,813 | $0.073 / $0.008 | $0.073 / $0.008 | $0.109 / $0.011 | $0.073 / $0.021 |
| Memory MCP (modelcontextprotocol/servers) | 1,769 | $0.071 / $0.008 | $0.071 / $0.008 | $0.106 / $0.010 | $0.071 / $0.020 |
| Colibri MCP (community, standard mode) | 1,729 | $0.069 / $0.008 | $0.069 / $0.008 | $0.104 / $0.010 | $0.069 / $0.020 |
| *Colibri MCP, code mode (CB_CODE_MODE=1)* ² † | 249 | $0.010 / $0.001 | $0.010 / $0.001 | $0.015 / $0.001 | $0.010 / $0.003 |
| Context7 MCP (Upstash) | 1,209 | $0.048 / $0.005 | $0.048 / $0.005 | $0.073 / $0.007 | $0.048 / $0.014 |
| tokenslim-mcp (Kamal Mosadegh) † | 639 | $0.026 / $0.003 | $0.026 / $0.003 | $0.038 / $0.004 | $0.026 / $0.007 |
| Fetch MCP (modelcontextprotocol/servers) † | 296 | $0.012 / $0.001 | $0.012 / $0.001 | $0.018 / $0.002 | $0.012 / $0.003 |
| pdf-slice (Kamal Mosadegh) † | 226 | $0.009 / <$0.001 | $0.009 / <$0.001 | $0.014 / $0.001 | $0.009 / $0.003 |

Gemini 4 Neon and grok-4.7: write = input rate, write fee and TTL unverified (implicit caching).

</details>

<details>
<summary>Heaviest Tools per Server (Top 5)</summary>

- **GitHub MCP Server (all documented toolsets)**: `projects_write` (1,567), `issue_write` (861), `custom_properties_write` (819), `repository_ruleset_read` (783), `create_repository_ruleset` (730)
- **Grafana MCP (grafana/mcp-grafana)**: `alerting_manage_rules` (1,358), `update_dashboard` (995), `query_loki_logs` (794), `alerting_manage_silences` (748), `get_panel_image` (583)
- **Notion MCP Server (official, local)**: `API-update-page-markdown` (1,268), `API-post-search` (1,083), `API-patch-page` (876), `API-post-page` (806), `API-query-data-source` (756)
- **Firecrawl MCP**: `firecrawl_search` (2,042), `firecrawl_agent` (1,552), `firecrawl_scrape` (977), `firecrawl_crawl` (943), `firecrawl_interact` (915)
- **Chrome DevTools MCP**: `emulate` (577), `get_css_styles` (459), `set_logpoints` (449), `evaluate_script` (431), `list_console_messages` (313)
- **Playwright MCP (Microsoft)**: `browser_take_screenshot` (372), `browser_emulate_media` (254), `browser_find` (250), `browser_evaluate` (236), `browser_fill_form` (230)
- **Filesystem MCP (modelcontextprotocol/servers)**: `edit_file` (399), `directory_tree` (315), `search_files` (302), `read_text_file` (239), `append_file` (188)
- **Git MCP (modelcontextprotocol/servers)**: `git_log` (366), `git_branch` (191), `git_diff` (171), `git_merge` (167), `git_create_branch` (147)
- **Terraform MCP Server (HashiCorp)**: `search_provider_docs` (475), `get_provider_capabilities` (299), `search_modules` (199), `search_policies` (187), `get_latest_module_version` (165)
- **Memory MCP (modelcontextprotocol/servers)**: `search_nodes` (290), `open_nodes` (231), `read_graph` (229), `delete_relations` (206), `create_entities` (198)
- **Colibri MCP (community, standard mode)**: `browse_do` (597), `browse_task` (317), `browse_read` (312), `browse_open` (228), `browse_screenshot` (84)
- **Context7 MCP (Upstash)**: `query-docs` (626), `resolve-library-id` (583)
- **tokenslim-mcp (Kamal Mosadegh)**: `tokenslim_compact` (174), `tokenslim_compress` (157), `tokenslim_trim` (157), `tokenslim_audit` (151)
- **Fetch MCP (modelcontextprotocol/servers)**: `fetch` (296)
- **pdf-slice (Kamal Mosadegh)**: `extract_pdf` (117), `verify_pdf` (109)

</details>

<details>
<summary>Methodology, Pricing Rates &amp; Exclusions</summary>

- **Turn-1 tokens**: tiktoken `o200k_base` count of compact JSON `{name, description, inputSchema}` per tool, summed. An estimate: it leaves out outputSchema, annotations and host wrapper text, and other vendors' tokenizers differ by roughly 10-20%.
- **Tokens / Tool**: turn-1 tokens divided by tool count, rounded. High with few tools = heavy per-tool schemas; high with many tools = sheer tool count.
- **Peak / Avg**: the heaviest tool's tokens divided by the average tokens per tool (unrounded mean), shown to 2 decimals. 1.00x means every tool costs the same; the higher the number, the more one tool dominates the list. Single-tool servers show a dash because there is nothing to compare against.
- **Boilerplate %**: tokens in repeated top-level parameter definitions (same name and identical schema in 2+ tools, first copy not counted) plus repeated tool-description sentences, over turn-1 tokens. A conservative lower bound.
- **Cost model (reference list prices, not quotes)**: turn-1 token counts come from our static MCP schema auditor (tiktoken `o200k_base`), and all provider cost estimates are normalized to o200k_base token counts for apples-to-apples comparison. Dollar figures are arithmetic on that count, not measurements: tool-definition block only, input tokens only, for a 20-turn session that re-sends the same tool list every turn. **Uncached** = 20 × tokens × input rate. **Warm cache** = a cold start with one cache write on turn 1 (tokens × write rate: 1.25× input on Claude Sonnet 5.5's 5-minute cache and 1.25× input on gpt-6.2-sol's 30-minute cache) plus 19 warm cache reads (tokens × read rate: 0.05× input on Claude Sonnet 5.5 and 0.05× input on gpt-6.2-sol). This assumes every turn arrives inside the cache lifetime (Anthropic: 5 minutes by default, refreshed on each hit; OpenAI: 30 minutes minimum on current models, roughly 5 to 10 minutes idle on older ones), a byte-identical prefix with tools in the same order, and no change to the tool set mid-session. Any tool-definition change, including a server announcing `tools/list_changed` that leads the host to send a different list, invalidates the cache and triggers a new write. If your gaps exceed the lifetime, warm cost can exceed uncached (up to the write multiple of uncached when every turn re-writes). Caching lowers price; it does not reduce how much of the context window the tool list occupies. gemini-4-neon (Standard) and grok-4.7 (&lt;200k prompt) are shown with write = input rate: write fee and TTL unverified (implicit caching).
- † Under 1,024 tokens. 1,024 is the common Anthropic/OpenAI standalone prefix minimum for caching (Gemini implicit caching needs 4,096), so these tool lists may not cache on their own. Real sessions with a system prompt or several servers usually clear it. No cost floor is applied.
- **Rates** (standard tier, short context): Anthropic Claude Sonnet 5.5: $2.0/M input, $0.1/M cached, $2.5/M cache write; OpenAI gpt-6.2-sol: $2.0/M input, $0.1/M cached, $2.5/M cache write; Google gemini-4-neon (Standard): $3.0/M input, $0.15/M cached, $3.0/M cache write (write = input, write fee and TTL unverified, implicit caching); xAI grok-4.7 (&lt;200k prompt): $2.0/M input, $0.5/M cached, $2.0/M cache write (write = input, write fee and TTL unverified, implicit caching).
- Tool lists are what each server advertises with no credentials and default settings. Servers with optional capability flags may expose more. Versions are the latest npm / PyPI release, Go tag or main-branch commit at run time.

**Swaps and exclusions**

- **Supabase MCP (supabase-community/supabase-mcp)** swapped out: server refuses to start without a personal access token, so no tool list without a login/key. Replaced by Exa MCP Server (exa-labs/exa-mcp-server).
- **Sentry MCP (getsentry/sentry-mcp)** swapped out: stdio server exits with 'Not authenticated' until you log in. Replaced by Everything reference server (modelcontextprotocol/servers) as the first fallback, which was itself replaced by iGamingTools MCP on 2026-12-08.
- **Everything reference server (modelcontextprotocol/servers)** swapped out: it was the fallback for Sentry MCP; removed on 2026-12-08 to make room for a community-requested public server. Replaced by iGamingTools MCP (https://mcp.i-gaming.tools/mcp), community request, 2026-12-08.
- **Postgres MCP Pro (crystaldba/postgres-mcp)** rotated out for the 2026-12-14 batch. **Colibri MCP** (t4zxxx1/colibri-mcp, community request) was added in its place as a ranked row, with **Colibri code mode** (CB_CODE_MODE=1) shown as an unranked companion row.
- **Firecrawl MCP** moved from a permanent slot to a rotating slot on 2026-12-14, so the permanent list is locked at 10. It stays on the leaderboard as a ranked row.
- **Exa MCP Server (exa-labs/exa-mcp-server) and iGamingTools MCP (https://mcp.i-gaming.tools/mcp)** rotated out on 2026-12-14 to make room for community requests. Replaced by tokenslim-mcp (kamalmosadegh/tokenslim-mcp) and pdf-slice (kamalmosadegh/pdf-slice), Kamal Mosadegh's local stdio servers, 2026-12-14.

</details>

<details>
<summary>Provenance &amp; Exact Commits Measured</summary>

| Server | Version / commit | How the tool list was obtained |
|---|---|---|
| GitHub MCP Server (all documented toolsets) | `f5e452b455dea3a18ff0a1db53e8e5881e66e888` | latest main commit; the tools listed in the README's tool list (all toolsets), read from `pkg/github/__toolsnaps__/<tool>.snap` (feature-flag/alternate variants in that folder excluded) |
| Grafana MCP (grafana/mcp-grafana) | `v1.6.3` | go install @latest, stdio tools/list, no Grafana URL or token |
| Notion MCP Server (official, local) | `a4c90f62901780cf5c3a6a98a78bcc69aa67a1f7` | stdio tools/list, no NOTION_TOKEN set |
| Firecrawl MCP | `3.43.1` | stdio tools/list, no API key set |
| Chrome DevTools MCP | `8c6159ed34145b0010343e89996c508dbfbdabec` | stdio tools/list, no browser launched |
| Playwright MCP (Microsoft) | `a01a6ab31664b05cae989d2037fa3aa373002f46` | stdio tools/list, default capabilities, no browser launched |
| Filesystem MCP (modelcontextprotocol/servers) | `2.4.3` | stdio tools/list with an empty allowed directory |
| Git MCP (modelcontextprotocol/servers) | `2026.12.11` | stdio tools/list from the PyPI release |
| Terraform MCP Server (HashiCorp) | `v1.4.1` | go install @latest, stdio tools/list, no token |
| Memory MCP (modelcontextprotocol/servers) | `2.2.3` | stdio tools/list |
| Colibri MCP (community, standard mode) | `bad036bcc79afa7dd679fa5bc3c7abdeff7a5736` | stdio tools/list via npx, default config (8 tools), no browser launched, no keys |
| Context7 MCP (Upstash) | `4.9.9` | stdio tools/list, no API key |
| tokenslim-mcp (Kamal Mosadegh) | `1.0.0` | stdio tools/list from the PyPI release in a clean venv (same package as uvx tokenslim-mcp), no API key |
| Fetch MCP (modelcontextprotocol/servers) | `2026.12.11` | stdio tools/list from the PyPI release |
| pdf-slice (Kamal Mosadegh) | `41dc94eec0f2bd199a61ed3baa54c53d10de3289` | latest main commit installed from source into a clean venv; stdio tools/list via the pdf-slice-mcp entrypoint, no API key, no PDF processed |
| GitHub MCP Server, default toolsets only (fair comparison) | `f5e452b455dea3a18ff0a1db53e8e5881e66e888` | default toolsets only: Context, Repositories, Issues, Pull Requests, Users |
| Colibri MCP, code mode (CB_CODE_MODE=1) | `bad036bcc79afa7dd679fa5bc3c7abdeff7a5736` | stdio tools/list via npx with CB_CODE_MODE=1 (1 tool, browse_code), no browser launched, no keys |

</details>
