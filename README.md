# Awesome Redmine AI

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[日本語版はこちら / Japanese](README.ja.md)

A curated list of resources for using **AI with Redmine** — AI plugins, MCP servers that let AI agents work with Redmine issues, local LLM setups, automation, GitHub integration, and the API clients and plugins that make it all work. Prefer durable official / project URLs.

**Discovery list only** — most Redmine AI projects are young and small; check compatibility with your Redmine version and review what data is sent to an LLM before installing. Badges show GitHub stats — ⭐ stars, latest release date (YYYY/MM/DD) and last commit — refreshed daily by [shvyac/b](https://github.com/shvyac/b).

## Contents

- [Official & distributions](#official--distributions)
- [AI plugins (inside Redmine)](#ai-plugins-inside-redmine)
- [MCP servers (AI agents → Redmine)](#mcp-servers-ai-agents--redmine)
- [Local LLM stack](#local-llm-stack)
- [Automation & workflows](#automation--workflows)
- [GitHub & chat integration](#github--chat-integration)
- [API clients](#api-clients)
- [Search & knowledge plugins (AI-friendly)](#search--knowledge-plugins-ai-friendly)
- [Related lists](#related-lists)
- [Contributing](#contributing)
- [shvyac's awesome lists](#shvyacs-awesome-lists)

---

## Official & distributions

- [Redmine](https://www.redmine.org/) ![](https://shvyac.github.io/b/redmine/redmine.svg) - Flexible open-source project management and issue tracking (Ruby on Rails). ([GitHub mirror](https://github.com/redmine/redmine))
- [Redmine Plugins Directory](https://www.redmine.org/plugins) - Official plugin directory.
- [Redmine REST API](https://www.redmine.org/projects/redmine/wiki/Rest_api) - Official REST API documentation, used by every MCP server and client below.
- [RedMica](https://www.redmica.jp/) ![](https://shvyac.github.io/b/redmica/redmica.svg) - Redmine-compatible distribution that ships upcoming Redmine features early (Japan). ([GitHub](https://github.com/redmica/redmica))
- [Docker Official Image for Redmine](https://github.com/docker-library/redmine) ![](https://shvyac.github.io/b/docker-library/redmine.svg) - Official container image; handy for a local AI test environment.

---

## AI plugins (inside Redmine)

- [Redmine AI Helper](https://github.com/haru/redmine_ai_helper) ![](https://shvyac.github.io/b/haru/redmine_ai_helper.svg) - The most complete AI plugin: chat sidebar, issue / wiki summaries, subtask generation, inline completion, typo checks, repository code explanation, project health reports (with charts, PDF / Markdown export), Office attachments passed to the AI as Markdown, built-in MCP server, and Qdrant vector search for similar / duplicate issues. Can run fully offline with Ollama via the OpenAI-compatible provider.
- [Redmine AI Summary](https://github.com/tuzumkuru/redmine_ai_summary) ![](https://shvyac.github.io/b/tuzumkuru/redmine_ai_summary.svg) - Generates AI summaries of issues.
- [Redmine AI Assistant](https://github.com/carolcoral/redmine_ai_assistant) ![](https://shvyac.github.io/b/carolcoral/redmine_ai_assistant.svg) - Unified AI capability hub that other Redmine plugins can call.
- [Redmine Local AI](https://github.com/juniorssalvador/redmine_local_ai) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/juniorssalvador/redmine_local_ai.svg) - Plugin that adds semantic search and summaries to Redmine using an on-premises Ollama model, so no data leaves your server; listed in the Redmine plugins directory (Redmine 7.1 / 6.x / 5.x).
- [Redmine GTT Assistant](https://github.com/gtt-project/redmine_gtt_assistant) ![](https://shvyac.github.io/b/gtt-project/redmine_gtt_assistant.svg) - "Smart assistant" for the GTT (geo-task-tracker) Redmine stack.
- [Redmine Agent](https://github.com/adhi-software/redmine_agent) ![](https://shvyac.github.io/b/adhi-software/redmine_agent.svg) - AI agent for natural-language queries against Redmine with any configurable LLM backend; custom and schedulable agents, attachments in chat (Redmine 7.0). Requires the companion [redmine_mcp](https://github.com/adhi-software/redmine_mcp) ![](https://shvyac.github.io/b/adhi-software/redmine_mcp.svg) plugin.
- [RedmineUP Agent](https://www.redmineup.com/pages/plugins/agent) - Plugin from RedmineUP (see the vendor page for licensing): drafts replies in the issue editor, summarizes issues / wiki pages / forum topics / versions, built-in MCP server for Claude, ChatGPT, Codex and Gemini CLI, and AI usage statistics (Redmine 7.0 / 6.1).
- [Plugin Compatibility Check](https://github.com/kbymhrs/redmine_plugin_check) ![](https://shvyac.github.io/b/kbymhrs/redmine_plugin_check.svg) - Read-only static analysis of installed plugins before a Redmine upgrade (3.x–7.x), with an AI-friendly Markdown report and optional analysis via any OpenAI-compatible API (works with local LLMs). ([Article](https://zenn.dev/kbymhrs/articles/redmine-plugin-compatibility-check?locale=en))

---

## MCP servers (AI agents → Redmine)

Connect any MCP-capable agent (Claude, Cursor, OpenCode, Cline, Continue, Qwen Code, …) to Redmine issues, projects, wikis, and time entries.

- [mcp-redmine](https://github.com/runekaagaard/mcp-redmine) ![](https://shvyac.github.io/b/runekaagaard/mcp-redmine.svg) - Covers close to 100% of the Redmine API (Python).
- [redmine-mcp-server (jztan)](https://github.com/jztan/redmine-mcp-server) ![](https://shvyac.github.io/b/jztan/redmine-mcp-server.svg) - Issues, projects, wikis, time tracking, agile boards, CRM, and RedmineUP Helpdesk tickets, with OAuth2 multi-user support (Python).
- [mcp-server-redmine](https://github.com/yonaka15/mcp-server-redmine) ![](https://shvyac.github.io/b/yonaka15/mcp-server-redmine.svg) - MCP server for Redmine (TypeScript).
- [redmine-cli](https://github.com/aarondpn/redmine-cli) ![](https://shvyac.github.io/b/aarondpn/redmine-cli.svg) - Redmine command-line client with agent Skills and MCP integration (Go).
- [redmine_tui (RedmineUP)](https://github.com/redmineup/redmine_tui) ![](https://shvyac.github.io/b/redmineup/redmine_tui.svg) - Official RedmineUP terminal UI + CLI in one Rust binary; coding agents read and change issues under a permission policy (`readonly` by default) with untrusted-content marking.
- [rmine](https://github.com/mehboobali98/rmine) ![](https://shvyac.github.io/b/mehboobali98/rmine.svg) - Redmine CLI designed for both developers and coding agents, with multi-server profiles and an installable Claude Code skill (Go).
- [rdm (whizystems/redmine-cli)](https://github.com/whizystems/redmine-cli) ![](https://shvyac.github.io/b/whizystems/redmine-cli.svg) - Agent-first Redmine CLI with Markdown output for LLMs, JSON envelopes for pipelines, and a reusable agent skill.
- [redmine-mcp-server (onozaty)](https://github.com/onozaty/redmine-mcp-server) ![](https://shvyac.github.io/b/onozaty/redmine-mcp-server.svg) - Comprehensive access to the Redmine REST API, including wiki page uploads (TypeScript).
- [agama-redmine-mcp](https://github.com/0xkillaflow/agama-redmine-mcp) ![](https://shvyac.github.io/b/0xkillaflow/agama-redmine-mcp.svg) - Work with issues using natural-language commands (TypeScript).
- [mcp-for-redmine](https://github.com/chspower1/mcp-for-redmine) ![](https://shvyac.github.io/b/chspower1/mcp-for-redmine.svg) - MCP server for Redmine (TypeScript).
- [mcp-redmine-oauth](https://github.com/tuzumkuru/mcp-redmine-oauth) ![](https://shvyac.github.io/b/tuzumkuru/mcp-redmine-oauth.svg) - MCP server with OAuth authentication; draft tools return a pre-filled Redmine form link so nothing is saved until the user submits it (Python).
- [redmine_mcp_plugin](https://github.com/joaoperfig/redmine_mcp_plugin) ![](https://shvyac.github.io/b/joaoperfig/redmine_mcp_plugin.svg) - Runs the MCP server inside Redmine as a plugin (Streamable HTTP at `/mcp`), using Redmine's own users, permissions and OAuth2 scopes; read-only by default (Redmine 6.1+, Ruby).
- [redmine-mcp (snowild)](https://github.com/snowild/redmine-mcp) ![](https://shvyac.github.io/b/snowild/redmine-mcp.svg) - MCP server for Redmine integration (Python).
- [redmine-ts](https://github.com/moddi3/redmine-ts) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/moddi3/redmine-ts.svg) - Typed TypeScript SDK for the Redmine REST API, plus an MCP server built on it for Claude, ChatGPT and coding agents (TypeScript).
- [redmine_mcp (hsbt)](https://github.com/hsbt/redmine_mcp) ![](https://shvyac.github.io/b/hsbt/redmine_mcp.svg) - Plugin that adds an MCP endpoint to Redmine so AI coding agents (Claude Code and other MCP clients) can search, read, create and update issues and read wiki pages (Ruby).
- [mcp_redmine (gabera)](https://github.com/gabera/mcp_redmine) ![](https://shvyac.github.io/b/gabera/mcp_redmine.svg) - Plugin that runs an MCP server inside Redmine at `/mcp`, exposing the whole REST API to Claude, Copilot, ChatGPT and others with each user's own permissions via Redmine's built-in OAuth2; no separate server (Redmine 6.1+, Ruby).

---

## Local LLM stack

Run the AI side on your own hardware so issue data never leaves your network.

- [Ollama](https://ollama.com/) ![](https://shvyac.github.io/b/ollama/ollama.svg) - Easiest local model runner with an OpenAI-compatible API (works with Redmine AI Helper's OpenAI-compatible provider). ([GitHub](https://github.com/ollama/ollama))
- [llama.cpp](https://github.com/ggml-org/llama.cpp) ![](https://shvyac.github.io/b/ggml-org/llama.cpp.svg) - C/C++ inference engine with an OpenAI-compatible server (`llama-server`).
- [Qdrant](https://qdrant.tech/) ![](https://shvyac.github.io/b/qdrant/qdrant.svg) - Self-hostable vector database used by Redmine AI Helper for similar-issue search. ([GitHub](https://github.com/qdrant/qdrant))
- [OpenCode](https://opencode.ai/) ![](https://shvyac.github.io/b/anomalyco/opencode.svg) - Open-source terminal coding agent; add a Redmine MCP server to read and update issues with a local model. ([GitHub](https://github.com/anomalyco/opencode))
- [Cline](https://cline.bot/) ![](https://shvyac.github.io/b/cline/cline.svg) - Autonomous coding agent (VS Code / CLI) with MCP and Ollama support. ([GitHub](https://github.com/cline/cline))
- [Continue](https://github.com/continuedev/continue) ![](https://shvyac.github.io/b/continuedev/continue.svg) - Open-source coding agent for IDEs and CLI with MCP support (company joined Cursor; the open-source code remains available).
- [Qwen Code](https://github.com/QwenLM/qwen-code) ![](https://shvyac.github.io/b/QwenLM/qwen-code.svg) - Terminal coding agent tuned for Qwen3-Coder models, with MCP support.
- [Langfuse](https://langfuse.com/) ![](https://shvyac.github.io/b/langfuse/langfuse.svg) - Self-hostable LLM observability; Redmine AI Helper can send traces to it. ([GitHub](https://github.com/langfuse/langfuse))

---

## Automation & workflows

- [n8n](https://n8n.io/) ![](https://shvyac.github.io/b/n8n-io/n8n.svg) - Self-hostable workflow automation with native AI / MCP support; reach Redmine through its HTTP Request node and the REST API (e.g. new issue → local LLM triage → chat notification). ([GitHub](https://github.com/n8n-io/n8n))
- [Redmine Custom Workflows](https://github.com/anteo/redmine_custom_workflows) ![](https://shvyac.github.io/b/anteo/redmine_custom_workflows.svg) - Ruby hooks on issue / project events; a place to call an LLM API.
- [Redmine Periodic Task](https://github.com/jperelli/Redmine-Periodic-Task) ![](https://shvyac.github.io/b/jperelli/Redmine-Periodic-Task.svg) - Create recurring issues on a schedule.

---

## GitHub & chat integration

- [redmine_github_hook](https://github.com/koppen/redmine_github_hook) ![](https://shvyac.github.io/b/koppen/redmine_github_hook.svg) - Notifies Redmine when commits are pushed to GitHub, linking commits to issues.
- [redmine_github](https://github.com/agileware-jp/redmine_github) ![](https://shvyac.github.io/b/agileware-jp/redmine_github.svg) - Connects a local Redmine to a remote GitHub repository (Agileware, Japan).
- [Redmine Git Hosting](https://github.com/redmine-git-hosting/redmine_git_hosting) ![](https://shvyac.github.io/b/redmine-git-hosting/redmine_git_hosting.svg) - Host Git repositories from Redmine.
- [redmine-slack](https://github.com/sciyoshi/redmine-slack) ![](https://shvyac.github.io/b/sciyoshi/redmine-slack.svg) - Slack notifications for Redmine.

---

## API clients

Build your own LLM scripts or agents on top of the Redmine REST API.

- [python-redmine](https://github.com/maxtepkeev/python-redmine) ![](https://shvyac.github.io/b/maxtepkeev/python-redmine.svg) - Python library for the Redmine API.
- [php-redmine-api](https://github.com/kbsali/php-redmine-api) ![](https://shvyac.github.io/b/kbsali/php-redmine-api.svg) - Object-oriented PHP client; v2.10 adds Redmine 7.0 support.
- [redmine-java-api](https://github.com/taskadapter/redmine-java-api) ![](https://shvyac.github.io/b/taskadapter/redmine-java-api.svg) - Java client for the Redmine API.
- [arcli](https://github.com/mightymatth/arcli) ![](https://shvyac.github.io/b/mightymatth/arcli.svg) - Redmine CLI (Go).

---

## Search & knowledge plugins (AI-friendly)

Good structure and search make Redmine data easier for AI to use.

- [Redmine Full Text Search](https://github.com/clear-code/redmine_full_text_search) ![](https://shvyac.github.io/b/clear-code/redmine_full_text_search.svg) - Fast full-text search with Groonga / PGroonga / Mroonga (strong Japanese support); v2.0.3 supports Redmine 7.0 and adds experimental semantic search on PostgreSQL + PGroonga.
- [Redmine Elasticsearch](https://github.com/Restream/redmine_elasticsearch) ![](https://shvyac.github.io/b/Restream/redmine_elasticsearch.svg) - Full-text search via Elasticsearch.
- [Redmine Knowledgebase](https://github.com/alexbevi/redmine_knowledgebase) ![](https://shvyac.github.io/b/alexbevi/redmine_knowledgebase.svg) - Knowledge-base articles inside Redmine.
- [Additionals](https://github.com/alphanodes/additionals) ![](https://shvyac.github.io/b/alphanodes/additionals.svg) - Dashboards, wiki macros, and a shared library for other plugins (AlphaNodes).
- [Additional Tags](https://github.com/alphanodes/additional_tags) ![](https://shvyac.github.io/b/alphanodes/additional_tags.svg) - Tags for issues and wiki pages.

---

## Related lists

- [alexandermeindl/awesome-redmine](https://github.com/alexandermeindl/awesome-redmine) ![](https://shvyac.github.io/b/alexandermeindl/awesome-redmine.svg) - General Redmine tools, plugins, and themes (not updated since 2022).
- [shvyac/awesome-local-llm](https://github.com/shvyac/awesome-local-llm) ![](https://shvyac.github.io/b/shvyac/awesome-local-llm.svg) - Local LLM engines, apps, and agents.
- [punkpeye/awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) ![](https://shvyac.github.io/b/punkpeye/awesome-mcp-servers.svg) - MCP servers of all kinds.
- [awesome-selfhosted/awesome-selfhosted](https://github.com/awesome-selfhosted/awesome-selfhosted) ![](https://shvyac.github.io/b/awesome-selfhosted/awesome-selfhosted.svg) - Self-hosted software in general.
- [sindresorhus/awesome](https://github.com/sindresorhus/awesome) ![](https://shvyac.github.io/b/sindresorhus/awesome.svg) - The Awesome meta-list.

---

## Contributing

Contributions welcome — open a pull request to add a resource, fix a broken link, or suggest a category.

Prefer **durable official / project URLs**, short blurbs, and actively maintained projects. Add a ⭐ star badge for GitHub projects, note the Redmine versions supported when known, and say whether a tool can run with a local LLM. Update both `README.md` and `README.ja.md` when you can.

---

## shvyac's awesome lists

All curated lists maintained by [shvyac](https://github.com/shvyac):

- [awesome-ai-dev-tools](https://github.com/shvyac/awesome-ai-dev-tools) ![](https://shvyac.github.io/b/_/awesome-ai-dev-tools.svg)
- [awesome-ai-image-video-music](https://github.com/shvyac/awesome-ai-image-video-music) ![](https://shvyac.github.io/b/_/awesome-ai-image-video-music.svg)
- [awesome-AI-Powered-Executive-Dashboards](https://github.com/shvyac/awesome-AI-Powered-Executive-Dashboards) ![](https://shvyac.github.io/b/_/awesome-AI-Powered-Executive-Dashboards.svg)
- [awesome-ai-tool-for-mechanical-engineering](https://github.com/shvyac/awesome-ai-tool-for-mechanical-engineering) ![](https://shvyac.github.io/b/_/awesome-ai-tool-for-mechanical-engineering.svg)
- [awesome-audio-softwares](https://github.com/shvyac/awesome-audio-softwares) ![](https://shvyac.github.io/b/_/awesome-audio-softwares.svg)
- [awesome-automotive-cae](https://github.com/shvyac/awesome-automotive-cae) ![](https://shvyac.github.io/b/_/awesome-automotive-cae.svg)
- [awesome-automotive-todo-mcp](https://github.com/shvyac/awesome-automotive-todo-mcp) ![](https://shvyac.github.io/b/_/awesome-automotive-todo-mcp.svg)
- [awesome-azure-ai-dynamics365-security](https://github.com/shvyac/awesome-azure-ai-dynamics365-security) ![](https://shvyac.github.io/b/_/awesome-azure-ai-dynamics365-security.svg)
- [awesome-ballroom-dance](https://github.com/shvyac/awesome-ballroom-dance) ![](https://shvyac.github.io/b/_/awesome-ballroom-dance.svg)
- [awesome-cad-cam-cae](https://github.com/shvyac/awesome-cad-cam-cae) ![](https://shvyac.github.io/b/_/awesome-cad-cam-cae.svg)
- [awesome-cms-ai](https://github.com/shvyac/awesome-cms-ai) ![](https://shvyac.github.io/b/_/awesome-cms-ai.svg)
- [awesome-compute-cluster-ai](https://github.com/shvyac/awesome-compute-cluster-ai) ![](https://shvyac.github.io/b/_/awesome-compute-cluster-ai.svg)
- [awesome-dashboards-visualization](https://github.com/shvyac/awesome-dashboards-visualization) ![](https://shvyac.github.io/b/_/awesome-dashboards-visualization.svg)
- [awesome-ghost-artists](https://github.com/shvyac/awesome-ghost-artists) ![](https://shvyac.github.io/b/_/awesome-ghost-artists.svg)
- [awesome-hamradio](https://github.com/shvyac/awesome-hamradio) ![](https://shvyac.github.io/b/_/awesome-hamradio.svg)
- [awesome-hpc](https://github.com/shvyac/awesome-hpc) ![](https://shvyac.github.io/b/_/awesome-hpc.svg)
- [awesome-iso27001-isms-tools](https://github.com/shvyac/awesome-iso27001-isms-tools) ![](https://shvyac.github.io/b/_/awesome-iso27001-isms-tools.svg)
- [awesome-local-llm](https://github.com/shvyac/awesome-local-llm) ![](https://shvyac.github.io/b/_/awesome-local-llm.svg)
- [awesome-m5stack-arduino](https://github.com/shvyac/awesome-m5stack-arduino) ![](https://shvyac.github.io/b/_/awesome-m5stack-arduino.svg)
- [awesome-map-gis](https://github.com/shvyac/awesome-map-gis) ![](https://shvyac.github.io/b/_/awesome-map-gis.svg)
- [awesome-mcp-ai](https://github.com/shvyac/awesome-mcp-ai) ![](https://shvyac.github.io/b/_/awesome-mcp-ai.svg)
- [awesome-meshless-cae](https://github.com/shvyac/awesome-meshless-cae) ![](https://shvyac.github.io/b/_/awesome-meshless-cae.svg)
- [awesome-online-services](https://github.com/shvyac/awesome-online-services) ![](https://shvyac.github.io/b/_/awesome-online-services.svg)
- [awesome-open-source-solvers](https://github.com/shvyac/awesome-open-source-solvers) ![](https://shvyac.github.io/b/_/awesome-open-source-solvers.svg)
- [awesome-osint-ai](https://github.com/shvyac/awesome-osint-ai) ![](https://shvyac.github.io/b/_/awesome-osint-ai.svg)
- [awesome-physical-ai-kaizen](https://github.com/shvyac/awesome-physical-ai-kaizen) ![](https://shvyac.github.io/b/_/awesome-physical-ai-kaizen.svg)
- [awesome-quantum](https://github.com/shvyac/awesome-quantum) ![](https://shvyac.github.io/b/_/awesome-quantum.svg)
- [awesome-redmine-ai](https://github.com/shvyac/awesome-redmine-ai) ![](https://shvyac.github.io/b/_/awesome-redmine-ai.svg)
- [awesome-requirements-system-ai](https://github.com/shvyac/awesome-requirements-system-ai) ![](https://shvyac.github.io/b/_/awesome-requirements-system-ai.svg)
- [awesome-reverse-engineering-ai](https://github.com/shvyac/awesome-reverse-engineering-ai) ![](https://shvyac.github.io/b/_/awesome-reverse-engineering-ai.svg)
- [awesome-trading-stock](https://github.com/shvyac/awesome-trading-stock) ![](https://shvyac.github.io/b/_/awesome-trading-stock.svg)
- [awesome-vpn-router-security](https://github.com/shvyac/awesome-vpn-router-security) ![](https://shvyac.github.io/b/_/awesome-vpn-router-security.svg)
- [awesome-web-app-design](https://github.com/shvyac/awesome-web-app-design) ![](https://shvyac.github.io/b/_/awesome-web-app-design.svg)
