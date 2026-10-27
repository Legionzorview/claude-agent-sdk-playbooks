# Production Anthropic Claude Agents, Tool Guardrails & Prompt Caching

Production Anthropic Claude Agents, Tool Guardrails & Prompt Caching — curated by Legion Zorvi (@Legionzorview) covering claude-agent-kit, anthropic, claude, claude-code.

- **Repository**: `Legionzorview/claude-agent-sdk-playbooks`
- **Skills**: 11 domain-native Agent Skills
- **Stacks**: C# / Entity Framework Core 9, Compiled Queries, RowVersion Concurrency & Split Queries (1), Claude Code Architecture (`CLAUDE.md`, `.claude/settings.json` & Hook Scripts) (1), Cursor MDC / Glob-Scoped Agent Rules, Monorepo Boundaries & Verification Contracts (1), Node.js ESM / Agent Skills Specification (SKILL.md & Progressive Disclosure) (1), Python / Anthropic SDK (`anthropic`) Extended Thinking & Tool Loop (1), Python / Multi-Backend Diffusion Video Pipelines, Shot Continuity & FFmpeg Muxing (1), TypeScript / Anthropic Messages API, Bounded Tool Loop, Prompt Caching & Budgets (1), TypeScript / Anthropic SDK (`@anthropic-ai/sdk`) Messages API (1), TypeScript / Cloudflare Workers, Durable Object Limiters, Cache API & WaitUntil (1), TypeScript / Drizzle ORM, PostgreSQL pgTable, Row Locking & Keyset Pagination (1), TypeScript / MCP SDK Server, Zod Tool Contracts, Stdio Hygiene & Root Containment (1)
- **Diagnostic Runtime**: Node.js ESM built-ins only (`node:fs`, `node:path`) — zero external dependencies, zero network calls, zero subprocesses
- **License**: [MIT](./LICENSE)

## Quick Install

Install the full skill pack with the Agent Skills CLI:

```bash
npx skills add Legionzorview/claude-agent-sdk-playbooks
```

List available skills or install specific skills selectively:

```bash
npx skills add Legionzorview/claude-agent-sdk-playbooks --list
npx skills add Legionzorview/claude-agent-sdk-playbooks --skill claude-agent-kit
npx skills add Legionzorview/claude-agent-sdk-playbooks --skill claude-agent-kit --skill anthropic
```

## Skills Catalog

| # | Skill | Title | Category | Stack Profile | Diagnostic Script | Install Command |
| ---: | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [`claude-agent-kit`](./skills/claude-agent-kit/SKILL.md) | Claude Agent Kit | AI Agents & Tool Use | TypeScript / Anthropic Messages API, Bounded Tool Loop, Prompt Caching & Budgets | [`check-claude-agent-kit.mjs`](./skills/claude-agent-kit/scripts/check-claude-agent-kit.mjs) | `npx skills add Legionzorview/claude-agent-sdk-playbooks --skill claude-agent-kit` |
| 2 | [`anthropic`](./skills/anthropic/SKILL.md) | Anthropic | Frontier Model Providers | TypeScript / Anthropic SDK (`@anthropic-ai/sdk`) Messages API | [`check-anthropic.mjs`](./skills/anthropic/scripts/check-anthropic.mjs) | `npx skills add Legionzorview/claude-agent-sdk-playbooks --skill anthropic` |
| 3 | [`claude`](./skills/claude/SKILL.md) | Claude | Frontier Model Providers | Python / Anthropic SDK (`anthropic`) Extended Thinking & Tool Loop | [`check-claude.mjs`](./skills/claude/scripts/check-claude.mjs) | `npx skills add Legionzorview/claude-agent-sdk-playbooks --skill claude` |
| 4 | [`claude-code`](./skills/claude-code/SKILL.md) | Claude Code | AI Coding Agents | Claude Code Architecture (`CLAUDE.md`, `.claude/settings.json` & Hook Scripts) | [`check-claude-code.mjs`](./skills/claude-code/scripts/check-claude-code.mjs) | `npx skills add Legionzorview/claude-agent-sdk-playbooks --skill claude-code` |
| 5 | [`agent-skills`](./skills/agent-skills/SKILL.md) | Agent Skills | Agent Ecosystems | Node.js ESM / Agent Skills Specification (SKILL.md & Progressive Disclosure) | [`check-agent-skills.mjs`](./skills/agent-skills/scripts/check-agent-skills.mjs) | `npx skills add Legionzorview/claude-agent-sdk-playbooks --skill agent-skills` |
| 6 | [`mcp-kit`](./skills/mcp-kit/SKILL.md) | MCP Kit | Model Context Protocol (MCP) | TypeScript / MCP SDK Server, Zod Tool Contracts, Stdio Hygiene & Root Containment | [`check-mcp-kit.mjs`](./skills/mcp-kit/scripts/check-mcp-kit.mjs) | `npx skills add Legionzorview/claude-agent-sdk-playbooks --skill mcp-kit` |
| 7 | [`ai-video-gen-kit`](./skills/ai-video-gen-kit/SKILL.md) | AI Video Gen Kit | AI Video Generation | Python / Multi-Backend Diffusion Video Pipelines, Shot Continuity & FFmpeg Muxing | [`check-ai-video-gen-kit.mjs`](./skills/ai-video-gen-kit/scripts/check-ai-video-gen-kit.mjs) | `npx skills add Legionzorview/claude-agent-sdk-playbooks --skill ai-video-gen-kit` |
| 8 | [`cloudflare-edge-kit`](./skills/cloudflare-edge-kit/SKILL.md) | Cloudflare Edge Kit | Edge Computing & Serverless | TypeScript / Cloudflare Workers, Durable Object Limiters, Cache API & WaitUntil | [`check-cloudflare-edge-kit.mjs`](./skills/cloudflare-edge-kit/scripts/check-cloudflare-edge-kit.mjs) | `npx skills add Legionzorview/claude-agent-sdk-playbooks --skill cloudflare-edge-kit` |
| 9 | [`cursor-rules-hub`](./skills/cursor-rules-hub/SKILL.md) | Cursor Rules Hub | AI Coding Workflows & Rules | Cursor MDC / Glob-Scoped Agent Rules, Monorepo Boundaries & Verification Contracts | [`check-cursor-rules-hub.mjs`](./skills/cursor-rules-hub/scripts/check-cursor-rules-hub.mjs) | `npx skills add Legionzorview/claude-agent-sdk-playbooks --skill cursor-rules-hub` |
| 10 | [`drizzle-sql-pro`](./skills/drizzle-sql-pro/SKILL.md) | Drizzle SQL Pro | Type-Safe SQL & ORM | TypeScript / Drizzle ORM, PostgreSQL pgTable, Row Locking & Keyset Pagination | [`check-drizzle-sql-pro.mjs`](./skills/drizzle-sql-pro/scripts/check-drizzle-sql-pro.mjs) | `npx skills add Legionzorview/claude-agent-sdk-playbooks --skill drizzle-sql-pro` |
| 11 | [`ef-core`](./skills/ef-core/SKILL.md) | EF Core | NET Data Access & ORM | C# / Entity Framework Core 9, Compiled Queries, RowVersion Concurrency & Split Queries | [`check-ef-core.mjs`](./skills/ef-core/scripts/check-ef-core.mjs) | `npx skills add Legionzorview/claude-agent-sdk-playbooks --skill ef-core` |

## Skill Summaries & References

| Skill | Summary | References |
| :--- | :--- | :--- |
| [`claude-agent-kit`](./skills/claude-agent-kit/SKILL.md) | Production Claude agent engineering kit implementing bounded `tool_use`/`tool_result` execution loops, ephemeral prompt caching, strict tool allowlists, and token/iteration circuit breakers. | [Architecture](./skills/claude-agent-kit/references/architecture-rules.md) · [Checklist](./skills/claude-agent-kit/references/verification-checklist.md) |
| [`anthropic`](./skills/anthropic/SKILL.md) | Production Anthropic Messages API integration in TypeScript covering pinned Claude model snapshots, ephemeral prompt caching, strict tool-choice structured extraction, stop_reason handling, and abort budgets. | [Architecture](./skills/anthropic/references/architecture-rules.md) · [Checklist](./skills/anthropic/references/verification-checklist.md) |
| [`claude`](./skills/claude/SKILL.md) | Production Claude Python architecture covering extended thinking budget configuration, preserving signed thinking blocks across tool turns, bounded tool loops, and typed usage telemetry. | [Architecture](./skills/claude/references/architecture-rules.md) · [Checklist](./skills/claude/references/verification-checklist.md) |
| [`claude-code`](./skills/claude-code/SKILL.md) | Production Claude Code repository engineering covering concise hierarchical CLAUDE.md playbooks, least-privilege .claude/settings.json permission allowlists, deterministic PreToolUse hooks, and subagent isolation. | [Architecture](./skills/claude-code/references/architecture-rules.md) · [Checklist](./skills/claude-code/references/verification-checklist.md) |
| [`agent-skills`](./skills/agent-skills/SKILL.md) | Production Agent Skills authoring and packaging patterns covering strict SKILL.md YAML frontmatter, progressive disclosure budgets, symlink-safe references, and deterministic CLI validators. | [Architecture](./skills/agent-skills/references/architecture-rules.md) · [Checklist](./skills/agent-skills/references/verification-checklist.md) |
| [`mcp-kit`](./skills/mcp-kit/SKILL.md) | Production Model Context Protocol (MCP) server kit implementing strict Zod tool contracts, symlink-safe workspace path confinement, structured `isError` responses, and clean stdio JSON-RPC framing. | [Architecture](./skills/mcp-kit/references/architecture-rules.md) · [Checklist](./skills/mcp-kit/references/verification-checklist.md) |
| [`ai-video-gen-kit`](./skills/ai-video-gen-kit/SKILL.md) | Production AI video generation kit orchestrating multi-shot diffusion storyboards across Wan, CogVideoX, and I2V adapters with pinned seeds, VRAM isolation, and atomic FFmpeg concat mastering. | [Architecture](./skills/ai-video-gen-kit/references/architecture-rules.md) · [Checklist](./skills/ai-video-gen-kit/references/verification-checklist.md) |
| [`cloudflare-edge-kit`](./skills/cloudflare-edge-kit/SKILL.md) | Production Cloudflare Workers edge kit combining Web Crypto HMAC request verification, Durable Object strongly consistent rate limiting, Cache API edge caching, and non-blocking `ctx.waitUntil` telemetry. | [Architecture](./skills/cloudflare-edge-kit/references/architecture-rules.md) · [Checklist](./skills/cloudflare-edge-kit/references/verification-checklist.md) |
| [`cursor-rules-hub`](./skills/cursor-rules-hub/SKILL.md) | Production Cursor `.cursor/rules/*.mdc` authoring hub covering tight glob scoping, zero-bloat context budgets, enforceable architectural invariants, and deterministic post-edit verification gates. | [Architecture](./skills/cursor-rules-hub/references/architecture-rules.md) · [Checklist](./skills/cursor-rules-hub/references/verification-checklist.md) |
| [`drizzle-sql-pro`](./skills/drizzle-sql-pro/SKILL.md) | Production Drizzle ORM and PostgreSQL engineering covering strongly typed `pgTable` schemas, atomic `FOR UPDATE` balance transactions, covering indexes, and cursor-based keyset pagination. | [Architecture](./skills/drizzle-sql-pro/references/architecture-rules.md) · [Checklist](./skills/drizzle-sql-pro/references/verification-checklist.md) |
| [`ef-core`](./skills/ef-core/SKILL.md) | Production Entity Framework Core engineering covering `AsNoTracking()` read projections, `AsSplitQuery()` cartesian-explosion prevention, `IsRowVersion()` optimistic concurrency, and `ExecuteUpdateAsync` bulk ops. | [Architecture](./skills/ef-core/references/architecture-rules.md) · [Checklist](./skills/ef-core/references/verification-checklist.md) |

## Repository Layout

Every skill lives under `skills/<slug>/` with five self-contained files:

```text
claude-agent-sdk-playbooks/
├── README.md
├── LICENSE
├── .gitignore
└── skills/
    └── claude-agent-kit/
        ├── SKILL.md
        ├── package.json
        ├── scripts/check-claude-agent-kit.mjs
        └── references/
            ├── architecture-rules.md
            └── verification-checklist.md
```

## Local Verification

Every diagnostic script runs directly with Node.js (zero `npm install` required) and supports `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node --check skills/claude-agent-kit/scripts/check-claude-agent-kit.mjs
node skills/claude-agent-kit/scripts/check-claude-agent-kit.mjs --json --cwd .
node skills/claude-agent-kit/scripts/check-claude-agent-kit.mjs --schema --cwd .
```

## License

MIT — Copyright (c) Legion Zorvi. See [LICENSE](./LICENSE).
