# Awesome Claude Code

[![GitHub stars](https://img.shields.io/github/stars/ethanstoner/awesome-claude-code?style=flat-square)](https://github.com/ethanstoner/awesome-claude-code/stargazers)
[![Last commit](https://img.shields.io/github/last-commit/ethanstoner/awesome-claude-code?style=flat-square)](https://github.com/ethanstoner/awesome-claude-code/commits/main)
[![License: MIT](https://img.shields.io/github/license/ethanstoner/awesome-claude-code?style=flat-square)](LICENSE)

> A curated list of plugins, MCP servers, tips, and resources for Claude Code — Anthropic's AI coding CLI.

[Claude Code](https://docs.anthropic.com/en/docs/claude-code) is Anthropic's agentic coding tool that lives in your terminal. It understands your entire codebase, can edit files, run commands, search code, and manage git workflows — all through natural language. This list collects the best community plugins, MCP integrations, configuration patterns, and tips to get the most out of it.

---

## Contents

- [Official Resources](#official-resources)
- [Community](#community)
- [Plugins](#plugins)
- [MCP Servers](#mcp-servers)
- [CLAUDE.md Patterns](#claudemd-patterns)
- [Settings & Permissions](#settings--permissions)
- [Hooks](#hooks)
- [Slash Commands & Skills](#slash-commands--skills)
- [Workflows](#workflows)
- [Memory System](#memory-system)
- [Example Config](#example-config)
- [Tips & Tricks](#tips--tricks)
- [Related Projects](#related-projects)
- [Contributing](#contributing)

---

## Official Resources

- [Claude Code](https://claude.ai/code) — official product page
- [Documentation](https://docs.anthropic.com/en/docs/claude-code) — official docs
- [GitHub](https://github.com/anthropics/claude-code) — source repository
- [Plugin Registry](https://github.com/anthropics/claude-plugins-official) — official plugin marketplace
- [MCP Specification](https://modelcontextprotocol.io) — Model Context Protocol docs
- [Changelog](https://github.com/anthropics/claude-code/releases) — release notes
- [Anthropic Blog](https://www.anthropic.com/blog) — announcements and deep dives

### Quick Start

```bash
npm install -g @anthropic-ai/claude-code
claude
```

## Community

- [r/ClaudeAI](https://reddit.com/r/ClaudeAI) — Reddit community
- [Anthropic Discord](https://discord.gg/anthropic) — official Discord server
- GitHub Topics: [claude-code](https://github.com/topics/claude-code), [claude-code-plugins](https://github.com/topics/claude-code-plugins)

### Tutorials & Guides

- [Anthropic Cookbook — Claude Code](https://github.com/anthropics/anthropic-cookbook/tree/main/misc/claude_code) — official examples and patterns
- [Claude Code Best Practices](https://docs.anthropic.com/en/docs/claude-code/best-practices) — tips from the Anthropic docs
- Community guides and tutorials can also be found on the [r/ClaudeAI subreddit](https://reddit.com/r/ClaudeAI) and [Anthropic Discord](https://discord.gg/anthropic)

### Community Directories

- [awesome-claude-code-plugins](https://github.com/ccplugins/awesome-claude-code-plugins) — community plugin directory
- [awesome-claude-plugins](https://github.com/ComposioHQ/awesome-claude-plugins) — another curated plugin list

## Plugins

### Official Plugins

From the [`claude-plugins-official`](https://github.com/anthropics/claude-plugins-official) registry. Install with `/plugin install name@claude-plugins-official`.

- **[Frontend Design](https://github.com/anthropics/claude-plugins-official)** — Production-grade frontend UI generation that avoids generic AI aesthetics. `~456k installs`
- **[Superpowers](https://github.com/obra/superpowers)** — 38 agents, 156 skills for TDD, debugging, planning, code review, and parallel development. `~356k installs`
- **[Context7](https://github.com/anthropics/claude-plugins-official)** — Live documentation lookup with version-specific code examples. `~231k installs`
- **[Code Review](https://github.com/anthropics/claude-plugins-official)** — Automated PR review with 5 parallel agents for compliance, bugs, and quality. `~213k installs`
- **[Code Simplifier](https://github.com/anthropics/claude-plugins-official)** — Simplifies and refines recently modified code while preserving functionality. `~178k installs`
- **[Feature Dev](https://github.com/anthropics/claude-plugins-official)** — 7-phase feature development workflow with explorer, architect, and reviewer agents. `~155k installs`
- **[Skill Creator](https://github.com/anthropics/claude-plugins-official)** — Tools for creating, improving, evaluating, and benchmarking custom skills. `~132k installs`
- **[Playwright](https://github.com/anthropics/claude-plugins-official)** — Browser automation and E2E testing within Claude Code.
- **[Figma](https://github.com/anthropics/claude-plugins-official)** — Connect to Figma design files, read frames/components, generate code from designs.
- **[Firecrawl](https://github.com/anthropics/claude-plugins-official)** — Web scraping that turns websites into clean LLM-ready data.
- **[Linear](https://github.com/anthropics/claude-plugins-official)** — Linear issue tracker integration for ticket management.
- **[Commit Commands](https://github.com/anthropics/claude-plugins-official)** — Git workflow with `/commit`, `/commit-push-pr`, `/clean_gone`.
- **[Hookify](https://github.com/anthropics/claude-plugins-official)** — Custom hook creation tool with conversation analyzer.
- **[Security Guidance](https://github.com/anthropics/claude-plugins-official)** — Security hook monitoring 9 vulnerability patterns (XSS, injection, eval, etc.).
- **[Session Report](https://github.com/anthropics/claude-plugins-official)** — Session reporting and summaries.

<details>
<summary><strong>LSP Plugins</strong> — Language Server Protocol integrations for enhanced code intelligence</summary>

typescript-lsp, pyright-lsp, rust-analyzer-lsp, gopls-lsp, clangd-lsp, csharp-lsp, kotlin-lsp, php-lsp, ruby-lsp, swift-lsp, lua-lsp, jdtls-lsp

Install any with `/plugin install <name>@claude-plugins-official`.

</details>

### Community Plugins

- **[Task Master AI](https://github.com/eyaltoledano/claude-task-master)** — AI-powered task management with 49 slash commands and MCP integration.
- **[claude-mem](https://github.com/thedotmack/claude-mem)** — Long-term memory across sessions using SQLite and vector embeddings.
- **[dev-browser](https://github.com/SawyerHood/dev-browser)** — Lightweight Chrome control using your existing logged-in browser sessions.
- **[Trail of Bits Security Skills](https://github.com/trailofbits/skills)** — 38 security-focused plugins for auditing, testing, and vulnerability analysis.
- **[agent-peer-review](https://github.com/jcputney/agent-peer-review)** — Peer reviews between Claude and Codex with escalation.

### Plugin Marketplaces

Plugin marketplaces are registries you can subscribe to for bulk access to curated plugins.

- **[claude-plugins-official](https://github.com/anthropics/claude-plugins-official)** — Built-in default marketplace with 33+ official plugins.
- **[obra/superpowers-marketplace](https://github.com/obra/superpowers-marketplace)** — Curated plugins around the Superpowers framework.
- **[trailofbits/skills](https://github.com/trailofbits/skills)** — 38 security-focused skills from Trail of Bits.
- **[alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills)** — 220+ skills for engineering, marketing, product, and compliance.
- **[levnikolaevich/claude-code-skills](https://github.com/levnikolaevich/claude-code-skills)** — Agile pipeline, multi-model review, and MCP server skills.

> The plugin ecosystem is growing rapidly. Run `/plugin` in Claude Code to browse available plugins interactively.

## MCP Servers

## CLAUDE.md Patterns

## Settings & Permissions

## Hooks

## Slash Commands & Skills

## Workflows

## Memory System

## Example Config

## Tips & Tricks

## Related Projects

## Contributing

Contributions are welcome! Please read the [contributing guidelines](CONTRIBUTING.md) before opening a pull request.
