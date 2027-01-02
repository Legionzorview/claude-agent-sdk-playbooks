# Claude Agent Sdk Playbooks

[![Skills Registry](https://img.shields.io/badge/Skills_Registry-Legionzorview%2Fclaude-agent-sdk-playbooks-0A66C2?logo=github)](https://skills.sh/Legionzorview/claude-agent-sdk-playbooks)
[![Agent Skills Spec](https://img.shields.io/badge/Agent_Skills-v1.12-blue)](https://skills.sh/Legionzorview/claude-agent-sdk-playbooks)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Agents](https://img.shields.io/badge/Agents-Claude_Code_%7C_Cursor_%7C_Codex_%7C_Windsurf-6E56CF)](https://skills.sh/Legionzorview/claude-agent-sdk-playbooks)

Production-ready AI coding agent skills for **Claude Agent Sdk Playbooks** (`claude-agent-kit`, `anthropic`, `claude`, `claude-code`, `agent-skills`, `mcp-kit`, `ai-video-gen-kit`, `cloudflare-edge-kit`, `cursor-rules-hub`, `drizzle-sql-pro`, `ef-core`), featuring deterministic workspace baseline diagnostics, architecture boundary rules, and pre-release verification checklists.

## Quick Install & Baseline Verification

Install and verify workspace baseline in one command with the [`skills`](https://www.npmjs.com/package/skills) CLI:

```bash
npx -y skills add Legionzorview/claude-agent-sdk-playbooks@claude-agent-kit -y && node .agents/skills/claude-agent-kit/scripts/check-claude-agent-kit.mjs --json
```

Or install the complete repository pack and run diagnostics:

```bash
npx -y skills add Legionzorview/claude-agent-sdk-playbooks -y && node .agents/skills/claude-agent-kit/scripts/check-claude-agent-kit.mjs --json
npx -y skills add Legionzorview/claude-agent-sdk-playbooks --skill claude-agent-kit --skill anthropic -y && node .agents/skills/claude-agent-kit/scripts/check-claude-agent-kit.mjs --json
```

## Included Skills (11)

| # | Skill | Domain | Diagnostic Script | Install Command | Summary |
| ---: | :--- | :--- | :--- | :--- | :--- |
| 1 | **[`claude-agent-kit`](./skills/claude-agent-kit/SKILL.md)** | AI Agents & Tool Use | [`check-claude-agent-kit.mjs`](./skills/claude-agent-kit/scripts/check-claude-agent-kit.mjs) | `npx -y skills add Legionzorview/claude-agent-sdk-playbooks@claude-agent-kit -y && node .agents/skills/claude-agent-kit/scripts/check-claude-agent-kit.mjs --json` | Production Claude agent engineering kit implementing bounded `tool_use`/`tool_result` execution loops, ephemeral pr... |
| 2 | **[`anthropic`](./skills/anthropic/SKILL.md)** | Frontier Model Providers | [`check-anthropic.mjs`](./skills/anthropic/scripts/check-anthropic.mjs) | `npx -y skills add Legionzorview/claude-agent-sdk-playbooks@anthropic -y && node .agents/skills/anthropic/scripts/check-anthropic.mjs --json` | Production Anthropic Messages API integration in TypeScript covering pinned Claude model snapshots, ephemeral promp... |
| 3 | **[`claude`](./skills/claude/SKILL.md)** | Frontier Model Providers | [`check-claude.mjs`](./skills/claude/scripts/check-claude.mjs) | `npx -y skills add Legionzorview/claude-agent-sdk-playbooks@claude -y && node .agents/skills/claude/scripts/check-claude.mjs --json` | Production Claude Python architecture covering extended thinking budget configuration, preserving signed thinking b... |
| 4 | **[`claude-code`](./skills/claude-code/SKILL.md)** | AI Coding Agents | [`check-claude-code.mjs`](./skills/claude-code/scripts/check-claude-code.mjs) | `npx -y skills add Legionzorview/claude-agent-sdk-playbooks@claude-code -y && node .agents/skills/claude-code/scripts/check-claude-code.mjs --json` | Production Claude Code repository engineering covering concise hierarchical CLAUDE.md playbooks, least-privilege .c... |
| 5 | **[`agent-skills`](./skills/agent-skills/SKILL.md)** | Agent Ecosystems | [`check-agent-skills.mjs`](./skills/agent-skills/scripts/check-agent-skills.mjs) | `npx -y skills add Legionzorview/claude-agent-sdk-playbooks@agent-skills -y && node .agents/skills/agent-skills/scripts/check-agent-skills.mjs --json` | Production Agent Skills authoring and packaging patterns covering strict SKILL.md YAML frontmatter, progressive dis... |
| 6 | **[`mcp-kit`](./skills/mcp-kit/SKILL.md)** | Model Context Protocol (MCP) | [`check-mcp-kit.mjs`](./skills/mcp-kit/scripts/check-mcp-kit.mjs) | `npx -y skills add Legionzorview/claude-agent-sdk-playbooks@mcp-kit -y && node .agents/skills/mcp-kit/scripts/check-mcp-kit.mjs --json` | Production Model Context Protocol (MCP) server kit implementing strict Zod tool contracts, symlink-safe workspace p... |
| 7 | **[`ai-video-gen-kit`](./skills/ai-video-gen-kit/SKILL.md)** | AI Video Generation | [`check-ai-video-gen-kit.mjs`](./skills/ai-video-gen-kit/scripts/check-ai-video-gen-kit.mjs) | `npx -y skills add Legionzorview/claude-agent-sdk-playbooks@ai-video-gen-kit -y && node .agents/skills/ai-video-gen-kit/scripts/check-ai-video-gen-kit.mjs --json` | Production AI video generation kit orchestrating multi-shot diffusion storyboards across Wan, CogVideoX, and I2V ad... |
| 8 | **[`cloudflare-edge-kit`](./skills/cloudflare-edge-kit/SKILL.md)** | Edge Computing & Serverless | [`check-cloudflare-edge-kit.mjs`](./skills/cloudflare-edge-kit/scripts/check-cloudflare-edge-kit.mjs) | `npx -y skills add Legionzorview/claude-agent-sdk-playbooks@cloudflare-edge-kit -y && node .agents/skills/cloudflare-edge-kit/scripts/check-cloudflare-edge-kit.mjs --json` | Production Cloudflare Workers edge kit combining Web Crypto HMAC request verification, Durable Object strongly cons... |
| 9 | **[`cursor-rules-hub`](./skills/cursor-rules-hub/SKILL.md)** | AI Coding Workflows & Rules | [`check-cursor-rules-hub.mjs`](./skills/cursor-rules-hub/scripts/check-cursor-rules-hub.mjs) | `npx -y skills add Legionzorview/claude-agent-sdk-playbooks@cursor-rules-hub -y && node .agents/skills/cursor-rules-hub/scripts/check-cursor-rules-hub.mjs --json` | Production Cursor `.cursor/rules/*.mdc` authoring hub covering tight glob scoping, zero-bloat context budgets, enfo... |
| 10 | **[`drizzle-sql-pro`](./skills/drizzle-sql-pro/SKILL.md)** | Type-Safe SQL & ORM | [`check-drizzle-sql-pro.mjs`](./skills/drizzle-sql-pro/scripts/check-drizzle-sql-pro.mjs) | `npx -y skills add Legionzorview/claude-agent-sdk-playbooks@drizzle-sql-pro -y && node .agents/skills/drizzle-sql-pro/scripts/check-drizzle-sql-pro.mjs --json` | Production Drizzle ORM and PostgreSQL engineering covering strongly typed `pgTable` schemas, atomic `FOR UPDATE` ba... |
| 11 | **[`ef-core`](./skills/ef-core/SKILL.md)** | NET Data Access & ORM | [`check-ef-core.mjs`](./skills/ef-core/scripts/check-ef-core.mjs) | `npx -y skills add Legionzorview/claude-agent-sdk-playbooks@ef-core -y && node .agents/skills/ef-core/scripts/check-ef-core.mjs --json` | Production Entity Framework Core engineering covering `AsNoTracking()` read projections, `AsSplitQuery()` cartesian... |

## Workspace Diagnostics

Each skill includes a read-only Node.js ESM workspace inspector under `skills/<slug>/scripts/check-<slug>.mjs` supporting `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node skills/claude-agent-kit/scripts/check-claude-agent-kit.mjs --json
node skills/claude-agent-kit/scripts/check-claude-agent-kit.mjs --schema
```

## License

MIT License — see [LICENSE](./LICENSE) for details.
