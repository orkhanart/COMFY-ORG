# Vibe Design Code

Guidelines, rules, and tools for AI-assisted development with ComfyUI Frontend.

## Purpose

This repository contains best practices for "vibe coding" - AI-assisted development that:
- Prevents hallucinations
- Ensures code quality
- Maintains security
- Follows project conventions

## Contents

| File | Description |
|------|-------------|
| [VIBE_CODING_GUIDE.md](./VIBE_CODING_GUIDE.md) | Main guide with workflow and best practices |
| [CLAUDE_MD_TEMPLATE.md](./CLAUDE_MD_TEMPLATE.md) | Templates for creating effective CLAUDE.md files |
| [RULES_AND_GUARDRAILS.md](./RULES_AND_GUARDRAILS.md) | Specific rules to prevent common issues |
| [MCP_SERVERS.md](./MCP_SERVERS.md) | MCP server setup for enhanced AI capabilities |
| [TESTING_QA.md](./TESTING_QA.md) | Testing strategies for AI-generated code |
| [sample-claude-commands/](./sample-claude-commands/) | Example slash commands for Claude Code |

## Quick Start

### 1. Set Up CLAUDE.md
Copy the template from `CLAUDE_MD_TEMPLATE.md` and customize for your project.

### 2. Install Slash Commands
Copy contents of `sample-claude-commands/` to `.claude/commands/` in your project:
```bash
cp -r sample-claude-commands/* /path/to/project/.claude/commands/
```

### 3. Configure MCP Servers (Optional)
Follow `MCP_SERVERS.md` to set up GitHub, Playwright, and other MCP servers.

## Key Principles

### The 45% Problem
According to Veracode 2025, **45% of AI-generated code introduces security vulnerabilities**. These guidelines help catch issues before they become problems.

### Verify, Don't Trust
- Read diffs before accepting
- Run tests after every change
- Check imports actually exist
- Validate types are correct

### Constrain the AI
Specific prompts lead to better results:
```
# BAD
"Add authentication"

# GOOD
"Add JWT authentication to the login endpoint.
Use the existing AuthService pattern in src/services/.
Store tokens in httpOnly cookies.
Add tests for success and failure cases."
```

## Workflow

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   EXPLORE   │────▶│    PLAN     │────▶│    CODE     │
└─────────────┘     └─────────────┘     └─────────────┘
       │                   │                   │
       │                   │                   │
       ▼                   ▼                   ▼
 Read files first    Think step by step   Implement one
 Understand context  Get approval first   step at a time
                                               │
                                               ▼
                                    ┌─────────────────┐
                                    │     VERIFY      │
                                    └─────────────────┘
                                           │
                                           ▼
                                    typecheck → lint
                                    → test → review
```

## Slash Commands

| Command | Purpose |
|---------|---------|
| `/feature <description>` | Implement a new feature |
| `/bugfix <description>` | Fix a bug |
| `/review <scope>` | Review code changes |
| `/verify` | Run all quality checks |
| `/component <name>` | Create a new component |
| `/explore <area>` | Explore codebase |

## Resources

### Official Documentation
- [Claude Code Best Practices (Anthropic)](https://www.anthropic.com/engineering/claude-code-best-practices)
- [Claude Code Documentation](https://docs.claude.com)

### Community Resources
- [Agent Rules Repository](https://github.com/steipete/agent-rules)
- [Vibe Coding Best Practices](https://www.softr.io/blog/vibe-coding-best-practices)

### Tools
- [MCP Server Catalog](https://mcpcat.io/)
- [AI Testing Tools](https://www.digitalocean.com/resources/articles/ai-testing-tools)

## Contributing

When adding to this guide:
1. Test recommendations in real projects
2. Include specific examples
3. Reference sources where applicable
4. Keep guidelines actionable and concise
