<div align="center">
  <h1>Awesome Claude Code Skills</h1>
  <p>
    <strong>A curated list of skills, plugins, workflows, and resources for <a href="https://claude.com/claude-code">Claude Code</a>.</strong>
  </p>
  <p>
    <a href="https://github.com/sindresorhus/awesome"><img src="https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg" alt="Awesome"></a>
    <a href="#contributing"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome"></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/license-CC0-blue.svg?style=flat-square" alt="CC0"></a>
  </p>
  <p>
    <sub>Claude Code is Anthropic's agentic coding tool. Skills, plugins and MCP servers extend it into any workflow.</sub>
  </p>
</div>

---

## Contents

- [What is a Claude Code Skill?](#what-is-a-claude-code-skill)
- [Official](#official)
- [Skill Marketplaces & Registries](#skill-marketplaces--registries)
- [Dev Workflow Skills](#dev-workflow-skills)
- [Code Review & Quality](#code-review--quality)
- [Testing](#testing)
- [Documentation](#documentation)
- [Database & Data](#database--data)
- [DevOps & Infrastructure](#devops--infrastructure)
- [Content & Writing](#content--writing)
- [Research & Analysis](#research--analysis)
- [MCP Servers](#mcp-servers)
- [Skill Builders & Scaffolds](#skill-builders--scaffolds)
- [Guides & Tutorials](#guides--tutorials)
- [Communities](#communities)
- [Contributing](#contributing)

---

## What is a Claude Code Skill?

A **Claude Code Skill** is a packaged set of instructions that teaches Claude Code how to handle a specific kind of task — a repo-specific workflow, a review checklist, a deploy pipeline. Skills live in `.claude/skills/` or ship as plugins and are invoked with the `Skill` tool.

Related concepts:

- **Plugins**: distributable bundles that can include skills, hooks, commands, and MCP servers.
- **MCP servers**: external services that give Claude new tools via the Model Context Protocol.
- **Hooks**: shell commands that fire on events (tool call, pre-commit, etc.).
- **Slash commands**: shortcuts invoked with `/name`.

> New here? Start with [Anthropic's official Claude Code documentation](https://docs.claude.com/claude-code).

## Official

- [Claude Code Documentation](https://docs.claude.com/claude-code) &mdash; official docs.
- [Anthropic Skills Repo](https://github.com/anthropics/skills) &mdash; first-party skills.
- [Claude Code SDK](https://docs.claude.com/claude-code/sdk) &mdash; build custom agents on top of Claude Code.
- [Model Context Protocol](https://modelcontextprotocol.io) &mdash; the protocol MCP servers speak.

## Skill Marketplaces & Registries

- [Anthropic Skills Repo](https://github.com/anthropics/skills) &mdash; the canonical first-party set.
- [MCP Registry](https://github.com/modelcontextprotocol/servers) &mdash; curated MCP servers (not skills, but the adjacent ecosystem).
- *More marketplaces will land here as the ecosystem grows &mdash; PRs welcome.*

## Dev Workflow Skills

Skills that handle the day-to-day of writing and shipping code.

- `code-review` &mdash; review the current diff for correctness, simplification, efficiency findings. *(Anthropic Skills)*
- `simplify` &mdash; cleanup pass for reuse, simplification, altitude. *(Anthropic Skills)*
- `init` &mdash; initialize a project's `CLAUDE.md` from the codebase.
- `security-review` &mdash; adversarial pass for security issues.

## Code Review & Quality

- `code-review` &mdash; dimension-aware review with verification pass.
- `simplify` &mdash; apply reuse and clarity cleanups to a diff.
- `security-review` &mdash; look for OWASP-class issues in changed code.

## Testing

- *Open slot.* If you ship a Claude Code skill for test generation, test triage, flaky-test diagnosis, or coverage analysis, send a PR.

## Documentation

- *Open slot.* README generators, docstring passes, changelog writers &mdash; PRs welcome.

## Database & Data

- *Open slot.* Migration review, query optimization, data-shape inference &mdash; PRs welcome.

## DevOps & Infrastructure

- `deploy-checklist` &mdash; walk through a deploy's prerequisites.
- `incident-response` &mdash; triage a live incident.
- *More open slots.*

## Content & Writing

- `draft-content` &mdash; blog posts, social, email, press copy.
- `brand-review` &mdash; brand voice and consistency pass.
- [Lead Scorer Outreach](https://github.com/nymphar-ai/lead-scorer-plugin) &mdash; B2B monitoring, LinkedIn content, prospect scoring, and deal tracking from Claude Code.
- `ux-copy` &mdash; microcopy, errors, empty states.

## Research & Analysis

- `deep-research` &mdash; coordinated research across sources into a narrative report.
- `competitive-brief` &mdash; competitor landscape summary.
- `metrics-review` &mdash; recurring metrics review.

## MCP Servers

MCP servers aren't skills, but they're what most non-trivial skills reach for. A living, filtered list:

- [GitHub MCP](https://github.com/github/github-mcp-server) &mdash; official.
- [Linear MCP](https://linear.app/docs/mcp) &mdash; official.
- [Supabase MCP](https://supabase.com/docs/guides/getting-started/mcp) &mdash; official.
- [Postgres MCP](https://github.com/modelcontextprotocol/servers/tree/main/src/postgres) &mdash; reference server.
- [Puppeteer MCP](https://github.com/modelcontextprotocol/servers/tree/main/src/puppeteer) &mdash; browser automation.
- [Filesystem MCP](https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem) &mdash; reference server.

> For an exhaustive list, see the official [MCP Registry](https://github.com/modelcontextprotocol/servers). Only noteworthy ones live here.

## Skill Builders & Scaffolds

- [claude-code-skill-builder](https://github.com/younespuri/claude-code-skill-builder) &mdash; CLI to scaffold a new skill with templates for common patterns. *(coming soon)*
- *Open slot for more scaffolders.*

## Guides & Tutorials

- [Anthropic: Writing effective skills](https://docs.claude.com/claude-code/skills) &mdash; official guidance.
- *Open slot for community guides.*

## Communities

- [Anthropic Discord](https://www.anthropic.com/discord) &mdash; official.
- [r/ClaudeAI](https://www.reddit.com/r/ClaudeAI/) &mdash; Reddit community.
- *Open slot for Persian/Arabic/other-language communities.*

---

## Contributing

Contributions are **welcome and encouraged**.

Before you open a PR, please check that your entry:

1. **Is directly a Claude Code skill, plugin, MCP server, or resource** &mdash; not general LLM content.
2. **Has a public home** (GitHub repo, docs site, or published package).
3. **Shows the problem it solves in one sentence** &mdash; the description should let a reader decide instantly whether it fits them.
4. **Lives in the right section** &mdash; and if no section fits, propose a new one in the PR.

Entries are sorted alphabetically within each section. Dead links, redirects, and abandoned repos are removed on sight.

**Format for a new entry:**

```markdown
- [name](https://github.com/user/repo) &mdash; one-sentence description of what it does and who it's for.
```

See [CONTRIBUTING.md](CONTRIBUTING.md) for the full guide.

---

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0)

To the extent possible under law, [Younes Pouryousef](https://github.com/younespuri) has waived all copyright and related or neighboring rights to this work.

---

<p align="center"><sub>Maintained by <a href="https://github.com/younespuri">@younespuri</a>. Spot something missing? <a href="https://github.com/younespuri/awesome-claude-code-skills/issues/new">Open an issue</a>.</sub></p>
