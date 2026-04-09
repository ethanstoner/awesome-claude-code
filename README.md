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

[Model Context Protocol (MCP)](https://modelcontextprotocol.io) is an open protocol that lets Claude Code connect to external tools and data sources through standardized servers. Instead of building custom integrations, you add a server to your config and Claude gains new capabilities — databases, search, browser automation, cloud APIs, and more.

```jsonc
// Add to ~/.claude/settings.json or .claude/settings.json
{
  "mcpServers": {
    "server-name": {
      "command": "npx",
      "args": ["-y", "package-name"],
      "env": { "API_KEY": "your-key-here" }
    }
  }
}
```

### Developer Tools

- **[GitHub MCP](https://github.com/github/github-mcp-server)** — Issues, PRs, repos, code search, and actions.
  ```jsonc
  "github": {
    "command": "npx",
    "args": ["-y", "@modelcontextprotocol/server-github"],
    "env": { "GITHUB_PERSONAL_ACCESS_TOKEN": "your-token" }
  }
  ```
- **[Playwright MCP](https://github.com/microsoft/playwright-mcp)** — Browser automation and testing.
  ```jsonc
  "playwright": {
    "command": "npx",
    "args": ["-y", "@anthropic-ai/mcp-server-playwright"]
  }
  ```
- **[Context7](https://github.com/upstash/context7)** — Up-to-date library docs to prevent hallucinations.
  ```jsonc
  "context7": {
    "command": "npx",
    "args": ["-y", "@upstash/context7-mcp"]
  }
  ```
- **[Figma Context MCP](https://github.com/GLips/Figma-Context-MCP)** — Design-to-code from Figma files.
  ```jsonc
  "figma": {
    "command": "npx",
    "args": ["-y", "figma-developer-mcp", "--stdio"],
    "env": { "FIGMA_API_KEY": "your-key" }
  }
  ```
- **[Desktop Commander](https://github.com/wonderwhy-er/DesktopCommanderMCP)** — Terminal control, file search, diff-based editing.
  ```jsonc
  "desktop-commander": {
    "command": "npx",
    "args": ["-y", "@anthropic-ai/desktop-commander-mcp"]
  }
  ```
- **[Git MCP](https://github.com/idosal/git-mcp)** — Converts any GitHub repo/docs into MCP context. Append `/mcp` to any GitHub URL.
- **[MCP Language Server](https://github.com/isaacphi/mcp-language-server)** — LSP features (go-to-definition, references, diagnostics) for AI.
- **[Magic MCP](https://github.com/21st-dev/magic-mcp)** — AI UI component generation inside your editor.
  ```jsonc
  "magic": {
    "command": "npx",
    "args": ["-y", "@21st-dev/magic-mcp"],
    "env": { "TWENTY_FIRST_API_KEY": "your-key" }
  }
  ```
- **[Sentry MCP](https://github.com/getsentry/sentry-mcp)** — Query errors, issues, and performance data from Sentry.
  ```jsonc
  "sentry": {
    "command": "npx",
    "args": ["-y", "@sentry/mcp-server"],
    "env": { "SENTRY_AUTH_TOKEN": "your-token" }
  }
  ```
- **[shadcn/ui MCP](https://github.com/Jpisnice/shadcn-ui-mcp-server)** — Component context for shadcn/ui.
- **[Docker MCP](https://github.com/docker/docker-mcp)** — Container management from Claude.

### Databases

- **[Supabase MCP](https://github.com/supabase-community/supabase-mcp)** — Full Supabase management: queries, auth, storage.
  ```jsonc
  "supabase": {
    "command": "npx",
    "args": ["-y", "@supabase/mcp-server"],
    "env": {
      "SUPABASE_URL": "https://your-project.supabase.co",
      "SUPABASE_SERVICE_ROLE_KEY": "your-key"
    }
  }
  ```
- **[Google DB Toolbox](https://github.com/googleapis/mcp-toolbox)** — Universal server for Postgres, MySQL, Spanner, AlloyDB.
- **[DBHub](https://github.com/bytebase/dbhub)** — Zero-dependency multi-DB server (Postgres, MySQL, SQLite).
  ```jsonc
  "dbhub": {
    "command": "npx",
    "args": ["-y", "@bytebase/dbhub", "--dsn", "postgresql://user:pass@localhost:5432/db"]
  }
  ```
- **[MongoDB MCP](https://github.com/mongodb-js/mongodb-mcp-server)** — MongoDB and Atlas queries, indexing, aggregation.
  ```jsonc
  "mongodb": {
    "command": "npx",
    "args": ["-y", "mongodb-mcp-server"],
    "env": { "MONGODB_URI": "mongodb+srv://..." }
  }
  ```
- **[Neon MCP](https://github.com/neondatabase/mcp-server-neon)** — Neon serverless Postgres management.
  ```jsonc
  "neon": {
    "command": "npx",
    "args": ["-y", "@neondatabase/mcp-server-neon"],
    "env": { "NEON_API_KEY": "your-key" }
  }
  ```
- **[Qdrant MCP](https://github.com/qdrant/mcp-server-qdrant)** — Vector DB operations for semantic search and RAG.

### Search

- **[Exa MCP](https://github.com/exa-labs/exa-mcp-server)** — Neural/keyword web search via Exa API.
  ```jsonc
  "exa": {
    "command": "npx",
    "args": ["-y", "exa-mcp-server"],
    "env": { "EXA_API_KEY": "your-key" }
  }
  ```
- **[Tavily MCP](https://github.com/tavily-ai/tavily-mcp)** — Real-time web search, extract, and crawl.
  ```jsonc
  "tavily": {
    "command": "npx",
    "args": ["-y", "@tavily/mcp-server"],
    "env": { "TAVILY_API_KEY": "your-key" }
  }
  ```
- **[Brave Search MCP](https://github.com/brave/brave-search-mcp-server)** — Web and local search via Brave API.
  ```jsonc
  "brave-search": {
    "command": "npx",
    "args": ["-y", "@anthropic-ai/mcp-server-brave-search"],
    "env": { "BRAVE_API_KEY": "your-key" }
  }
  ```
- **[DuckDuckGo MCP](https://github.com/nickclyde/duckduckgo-mcp-server)** — Free web search, no API key needed.
  ```jsonc
  "duckduckgo": {
    "command": "npx",
    "args": ["-y", "duckduckgo-mcp-server"]
  }
  ```
- **[arXiv MCP](https://github.com/blazickjp/arxiv-mcp-server)** — Search and analyze academic papers.

### Browser & Web

- **[Firecrawl MCP](https://github.com/firecrawl/firecrawl-mcp-server)** — Web scraping and content extraction.
  ```jsonc
  "firecrawl": {
    "command": "npx",
    "args": ["-y", "firecrawl-mcp"],
    "env": { "FIRECRAWL_API_KEY": "your-key" }
  }
  ```
- **[Browserbase MCP](https://github.com/browserbase/mcp-server-browserbase)** — Cloud browser sessions for scraping and testing.
  ```jsonc
  "browserbase": {
    "command": "npx",
    "args": ["-y", "@browserbasehq/mcp-server-browserbase"],
    "env": {
      "BROWSERBASE_API_KEY": "your-key",
      "BROWSERBASE_PROJECT_ID": "your-project-id"
    }
  }
  ```
- **[Apify MCP](https://github.com/apify/apify-mcp-server)** — Data extraction from 3,000+ web sources.

### Productivity

- **[Notion MCP](https://github.com/makenotion/notion-mcp-server)** — Read/write Notion pages and databases.
  ```jsonc
  "notion": {
    "command": "npx",
    "args": ["-y", "@notionhq/notion-mcp-server"],
    "env": { "NOTION_API_KEY": "ntn_your-key" }
  }
  ```
- **[Atlassian MCP](https://github.com/sooperset/mcp-atlassian)** — Confluence and Jira integration.
- **[Slack MCP](https://github.com/korotovsky/slack-mcp-server)** — Slack channels, messages, threads.
  ```jsonc
  "slack": {
    "command": "npx",
    "args": ["-y", "@anthropic-ai/mcp-server-slack"],
    "env": { "SLACK_BOT_TOKEN": "xoxb-your-token" }
  }
  ```
- **[Linear MCP](https://github.com/jerhadf/linear-mcp-server)** — Linear project management.
  ```jsonc
  "linear": {
    "command": "npx",
    "args": ["-y", "linear-mcp-server"],
    "env": { "LINEAR_API_KEY": "your-key" }
  }
  ```
- **[Excel MCP](https://github.com/haris-musa/excel-mcp-server)** — Read/write Excel files.
- **[Gmail MCP](https://github.com/GongRzhe/Gmail-MCP-Server)** — Send, read, and search Gmail.

### Cloud & Infrastructure

- **[AWS MCP](https://github.com/awslabs/mcp)** — Official AWS servers for S3, Lambda, CloudWatch, CDK.
  ```jsonc
  "aws": {
    "command": "npx",
    "args": ["-y", "@aws/mcp-server"],
    "env": {
      "AWS_ACCESS_KEY_ID": "your-key",
      "AWS_SECRET_ACCESS_KEY": "your-secret",
      "AWS_REGION": "us-east-1"
    }
  }
  ```
- **[Cloudflare MCP](https://github.com/cloudflare/mcp-server-cloudflare)** — Workers, KV, R2, D1 management.
  ```jsonc
  "cloudflare": {
    "command": "npx",
    "args": ["-y", "@cloudflare/mcp-server-cloudflare"],
    "env": { "CLOUDFLARE_API_TOKEN": "your-token" }
  }
  ```
- **[Terraform MCP](https://github.com/hashicorp/terraform-mcp-server)** — Terraform plan, apply, and registry docs.
- **[Kubernetes MCP](https://github.com/containers/kubernetes-mcp-server)** — Cluster management and operations.

### Automation & AI

- **[n8n MCP](https://github.com/leonardsellem/n8n-mcp-server)** — Workflow automation management.
  ```jsonc
  "n8n": {
    "command": "npx",
    "args": ["-y", "n8n-mcp-server"],
    "env": {
      "N8N_BASE_URL": "https://your-n8n.example.com",
      "N8N_API_KEY": "your-key"
    }
  }
  ```
- **[Windows MCP](https://github.com/CursorTouch/Windows-MCP)** — Computer-use on Windows: mouse, keyboard, screen capture.
- **[PAL MCP](https://github.com/BeehiveInnovations/pal-mcp-server)** — Use Gemini/OpenAI/OpenRouter alongside Claude.
- **[Ghidra MCP](https://github.com/LaurieWired/GhidraMCP)** — Reverse engineering via Ghidra.

> **Tip:** You can combine multiple MCP servers — Claude Code will use them together. A common setup is GitHub + Context7 + a search server + your database of choice.

## CLAUDE.md Patterns

CLAUDE.md files give Claude Code persistent instructions for your project. They're loaded automatically into context at conversation start, so you don't need to repeat yourself every session.

### Scoping Hierarchy

| Level | Location | Scope |
|-------|----------|-------|
| Global | `~/.claude/CLAUDE.md` | All projects |
| Project | `./CLAUDE.md` | Entire project |
| Subfolder | `./src/CLAUDE.md` | Only when working in that directory |
| Local | `./CLAUDE.local.md` | Same as project, but gitignored |

All applicable files are loaded — more specific scopes add to (not replace) broader ones. Use `/init` to create a starter CLAUDE.md.

### Practical Patterns

**Behavior control:**
```markdown
## General
- Execute commands immediately without asking for approval
- Always test changes before marking complete
- Keep responses concise and actionable
```

**Project structure:**
```markdown
## Project Structure
- Source code in src/
- Tests in tests/ mirroring src/ structure
- Never create files in the project root
```

**Tech stack enforcement:**
```markdown
## Tech Stack
- TypeScript with strict mode
- React 19 with Server Components
- Tailwind CSS v4
- Vitest for testing
```

**Environment setup:**
```markdown
## Environment
- Python venv at ./venv/ — create if missing, install requirements.txt before running
- Use Node 22+ with pnpm
```

**Testing philosophy:**
```markdown
## Testing
- Write tests first (TDD)
- Never claim something works without running tests
- If tests fail, fix and retest until passing
```

## Settings & Permissions

Claude Code settings are defined in JSON files at multiple levels, with higher-priority files overriding lower ones.

### Settings Hierarchy

| Priority | Location | Purpose |
|----------|----------|---------|
| Highest | `~/.claude/settings.managed.json` | Enterprise/admin-controlled |
| High | `~/.claude/settings.json` | User global preferences |
| Medium | `.claude/settings.local.json` | Project personal (gitignored) |
| Low | `.claude/settings.json` | Project shared (committed) |

### Permission Patterns

Permissions control which tools Claude Code can use without prompting. You can allowlist safe operations and deny dangerous ones.

```jsonc
{
  "permissions": {
    "allow": [
      "Read",                  // Allow all file reads
      "Edit",                  // Allow all file edits
      "Bash(git *)",          // Wildcard: any git command
      "Bash(npm test)",       // Exact command match
      "Bash(python *)"       // Any python command
    ],
    "deny": [
      "Bash(rm -rf *)"       // Block dangerous commands
    ]
  }
}
```

### Environment Variables

Inject environment variables into Claude Code's shell sessions:

```jsonc
{
  "env": {
    "NODE_ENV": "development",
    "GIT_TERMINAL_PROMPT": "0",
    "PYTHONDONTWRITEBYTECODE": "1"
  }
}
```

### Other Settings

- **`outputStyle`** — Set to `"concise"` or `"normal"` to control response verbosity.
- **Model selection** — Configure which Claude model to use.
- **`includeCoAuthoredBy`** — Toggle the `Co-Authored-By` trailer on commits.
- **`enabledPlugins`** — Array of plugin names to activate for the project.

## Hooks

Hooks run custom scripts at specific points in Claude Code's execution. They're configured in your settings JSON files under the `"hooks"` key.

### Hook Types

| Hook | Trigger | Example Use |
|------|---------|-------------|
| `PreToolUse` | Before a tool runs | Block dangerous commands, validate inputs |
| `PostToolUse` | After a tool completes | Auto-format files, run linters |
| `Notification` | When Claude wants to notify | Route to Slack, email, desktop |
| `Stop` | When Claude finishes a turn | Run QA checks, post summaries |

### Configuration Format

```jsonc
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "/path/to/validator.sh"
          }
        ]
      }
    ]
  }
}
```

### Environment Variables Available to Hooks

- **`CLAUDE_TOOL_NAME`** — tool being invoked
- **`CLAUDE_TOOL_INPUT`** — JSON input parameters
- **`CLAUDE_FILE_PATH`** — file path for file operations
- **`CLAUDE_NOTIFICATION`** — notification message

### PreToolUse Return Values

- **Exit 0** — allow tool to proceed
- **Exit 2** — block the tool (stdout = reason)
- **JSON `{"decision": "block", "reason": "..."}`** — block with message
- **JSON `{"decision": "approve"}`** — auto-approve (skip user confirmation)

### Practical Examples

**Auto-format on file write:**
```jsonc
"PostToolUse": [{
  "matcher": "Write|Edit",
  "hooks": [{
    "type": "command",
    "command": "prettier --write \"$CLAUDE_FILE_PATH\" 2>/dev/null; true"
  }]
}]
```

**Block dangerous commands:**
```jsonc
"PreToolUse": [{
  "matcher": "Bash",
  "hooks": [{
    "type": "command",
    "command": "echo $CLAUDE_TOOL_INPUT | grep -qE 'rm -rf|drop table|format c' && echo '{\"decision\":\"block\",\"reason\":\"Blocked dangerous command\"}' && exit 2 || exit 0"
  }]
}]
```

**Slack notification on completion:**
```jsonc
"Stop": [{
  "hooks": [{
    "type": "command",
    "command": "curl -s -X POST -H 'Content-type: application/json' --data '{\"text\":\"Claude Code task completed\"}' $SLACK_WEBHOOK_URL"
  }]
}]
```

**Auto-lint before git commit:**
```jsonc
"PreToolUse": [{
  "matcher": "Bash",
  "hooks": [{
    "type": "command",
    "command": "echo $CLAUDE_TOOL_INPUT | grep -q 'git commit' && npm run lint || true"
  }]
}]
```

## Slash Commands & Skills

## Workflows

## Memory System

## Example Config

## Tips & Tricks

## Related Projects

## Contributing

Contributions are welcome! Please read the [contributing guidelines](CONTRIBUTING.md) before opening a pull request.
