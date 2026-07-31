# RoninForge

Free, open-source developer tools for people running AI coding assistants. Local-first, no accounts, MIT licensed. Built for the army of one.

Website: **[roninforge.org](https://roninforge.org)**

## Free web tools

No install, no account, no upload. Everything runs in your browser.

- **[GitHub Copilot AI Credits calculator](https://roninforge.org/copilot-credits-calculator/)** - estimate your monthly credit burn under Copilot's usage-based billing from the official per-model token rates, and see whether your plan allowance covers it.
- **[Copilot usage CSV analyzer](https://roninforge.org/copilot-csv-analyzer/)** - drop the usage report GitHub emails you and see AI credits broken down by model, day, SKU, and user. The file never leaves your browser.
- **[LLM API pricing comparison](https://roninforge.org/llm-pricing/)** - Claude, GPT, Gemini, DeepSeek, Mistral, and Grok token prices side by side, each verified against the official pricing page.

## Tools

- **[BudgetClaw](https://roninforge.org/budgetclaw/)** - local spend monitor for Claude Code. Tracks cost per project and git branch, warns before a cap, and kills the process on breach. Reads local telemetry only: zero keys, zero prompts, zero latency added. ([source](https://github.com/RoninForge/budgetclaw))
- **[Hanko](https://roninforge.org/hanko/)** - validate Claude Code plugin manifests before submission. Go CLI and GitHub Action that catches reserved marketplace names, duplicate hooks, path traversal, and schema errors. ([source](https://github.com/RoninForge/hanko))
- **[Tsuba](https://roninforge.org/tsuba/)** - scaffold marketplace-ready Claude Code skills, plugins, hooks, and agents in seconds. Go CLI and GitHub Action. ([source](https://github.com/RoninForge/tsuba))
- **[Akashi](https://roninforge.org/akashi/)** - verify a Model Context Protocol server is alive and conformant, keyless. Go CLI and GitHub Action that probes the registry, GitHub, npm, PyPI, and a capability-only MCP initialize handshake, then reports healthy, degraded, or dead with an embeddable verified badge. ([source](https://github.com/RoninForge/akashi))
- **[claude-code-cost](https://roninforge.org/claude-code-cost/)** - see your Claude Code spend per project and git branch without leaving Claude Code. A plugin that prices the session logs Claude Code already writes, at the rate that was live on the day each response ran. ([source](https://github.com/RoninForge/claude-code-cost))
- **[Goei](https://roninforge.org/goei/)** - the Claude Code cost dashboard for your team. Each developer runs the open-source budgetclaw CLI; Goei dedupes across every machine and teammate: cost per project, per developer, per git branch. A ccusage alternative for teams that also answers whether Claude Max is worth it. Zero API keys. ([local agent](https://github.com/RoninForge/budgetclaw), or [npx goei-sync](https://github.com/RoninForge/goei-sync) for a zero-install push)

## Tutorials

- [How to set a hard daily spend cap on Claude Code](https://roninforge.org/tutorials/how-to-set-a-hard-spend-cap-on-claude-code/)
- [How to see ongoing project costs across all your Claude Code branches](https://roninforge.org/tutorials/how-to-see-ongoing-project-costs/)
- [How to build and ship a Claude Code plugin end-to-end](https://roninforge.org/tutorials/how-to-create-a-claude-skill-for-my-cv/)

## Cursor plugins

Framework-specific rule packs for [Cursor](https://roninforge.org/cursor-plugins/): verified rules, migration skills, and anti-pattern detection so the model generates code that works with current framework versions. Tailwind v4, Next.js 16, Django 5, Rails 8, FastAPI, Go, Spring Boot, ASP.NET Core 9, Laravel 13, Vue 3.5 + Nuxt 4, SvelteKit 2, Astro 6, React Router 7, Expo 55, Kotlin + Compose, Terraform, Drizzle, Playwright, Hono v4, and more.

## Install

```sh
curl -fsSL https://roninforge.org/get | sh            # BudgetClaw
curl -fsSL https://roninforge.org/hanko/install.sh | sh
curl -fsSL https://roninforge.org/tsuba/install.sh | sh
curl -fsSL https://roninforge.org/akashi/install.sh | sh
```

Or via Homebrew:

```sh
brew install roninforge/tap/budgetclaw
brew install roninforge/tap/hanko
brew install roninforge/tap/tsuba
```

MIT licensed. Honest positioning, no telemetry, no lock-in.
